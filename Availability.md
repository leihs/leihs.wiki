## Availability

* [Abstract](#user-content-abstract)
* [Definition](#user-content-definition)
* [Computation](#user-content-computation)
    * [Running reservations](#user-content-running-reservations)
    * [Initial available quantities of the entitlement groups](#user-content-initial-available-quantities-of-the-entitlement-groups)
    * [Changes of available quantities](#user-content-changes-of-available-quantities)
    * [General group](#user-content-general-group)
    * [Example](#user-content-example)
* [Use Cases](#user-content-use-cases)
    * [Booking calendar](#user-content-booking-calendar)
    * [Model's timeline](#user-content-models-timeline)
* [Overbooking](#user-content-overbooking)
    * [Soft overbooking](#user-content-soft-overbooking)
    * [Hard overbooking](#user-content-hard-overbooking)
* [Self-blocking](#user-content-self-blocking)
* [Alternative pickup locations](#user-content-alternative-pickup-locations)
    * [Transfer buffers](#user-content-transfer-buffers)
    * [Example with a pickup location](#user-content-example-with-a-pickup-location)
    * [Booking calendar at an alternative pickup location](#user-content-booking-calendar-at-an-alternative-pickup-location)
* [Factors of influence](#user-content-factors-of-influence)
* [Notes](#user-content-notes)

### Abstract

*Availability* is the core concept of the reservation system provided by leihs. It is the basis for optimal distribution of items of some particular model among customers of a particular inventory pool. It enables a customer as well as a lending manager an accurate planning of the borrow resp. lending process in short- and middle term manner.

### Definition

Given a model, an inventory pool, entitlements for groups within the inventory pool and reservations done for the model:

*The availability of the model within the inventory pool represents time-clustered distribution of available quantities of the model across the entitlement groups of the inventory pool considering their entitled quantities. These time-clusters together with their available quantities are derived from the start-/end-dates as well as the quantities of the reservations created by the people pertaining to the respective entitlement groups and some other factors.*

### Computation

The computation is implemented twice:
* in the shared Clojure code ([`leihs.core.availability`](https://github.com/leihs/leihs-clj-shared/tree/master/src/leihs/core/availability)), used by the borrow and the new lending app,
* in the legacy application ([`app/models/availability/main.rb`](https://github.com/leihs/leihs_legacy/blob/master/app/models/availability/main.rb)), used by the legacy lending and inventory sections.

Both follow the same algorithm described below; the differences are noted where they apply. *Today* is determined in the time zone configured in the settings.

#### Running reservations

The starting position for the computation are the so-called **running reservations** for the model in the inventory pool. Each of these reservations must fulfill the following conditions:
* The type is an `ItemLine`.
* The status is not `draft`, `rejected`, `canceled` or `closed`.
* The `unsubmitted` reservation is **not** from an expired basket (expired: `updated_at < (now() - settings.timeout_minutes)`, see [Borrow: basket and timeout](Borrow:-basket-and-timeout)).
* It is not a reservation whose end date is in the past while no item is assigned (`end_date < today AND item_id IS NULL`). Reservations with an assigned item and an end date in the past are running (late return).
* If an item is assigned, it is borrowable (`items.is_borrowable = TRUE`).

They are sorted as follows:
* `created_at ASC`

***This order has impact on the outcome of the computation of the available quantities across entitlement groups. In case of a conflict (overbooking), reservations of users created earlier are prioritised higher (see soft overbooking example; model's timeline; unavailable/not guaranteed item line).***

#### Initial available quantities of the entitlement groups

The initial available quantity of an entitlement group is its entitled quantity. The system does not guarantee that this quantity is actually available (e.g. due to retirement of items); a shortage shows up in the *general group* (see [Hard overbooking](#user-content-hard-overbooking)). This way the lending managers see all the possible conflicts and their causes.

#### Changes of available quantities

The main idea of the availability computation is based on so-called **changes of available quantity** (from now on referred to simply as *changes*). Such a change comprises of two parts:
1. A date on which some quantity of the model is either returned back or can be handed over. 
2. A new distribution of the available quantities among entitlement groups starting from the given date upto the succeeding one.

The first change is always today's. Changes of the past are irrelevant.

The *changes* are computed as follows:
* For every reservation in *running reservations* do:
    1. Determine the time span in which the quantity of one item of the model is unavailable for. Factors to consider:
        * Is an item already assigned?
        * Do we deal with a delayed, outstanding return of the item (late reservation)? If yes, the item is considered unavailable until today plus the replacement interval of 1 month. Only signed reservations that are not returned can be late.
        * Is start or end date in the past?
        * What is the maintenance period of the model? It is added to the end date, counting the open days of the inventory pool. Only the legacy application considers it.
        * Does the reservation have an alternative pickup location? If yes, the transfer buffers of the inventory pool widen the time span (see [Transfer buffers](#user-content-transfer-buffers)).

       NOTE: This time span does not necessarily need to be the same as `reservation.start_date` - `reservation.end_date`.

    2. Check and ensure existence of changes in respect to the lower and upper bound dates of the time span:
        1. Unless a change exists for the lower bound date, then create one.
        2. Unless a change exists for the date *just 1 day after* the upper bound date, then create one.
       
       The newly created changes get the copy of the group allocations from those preceding them.

    3. Determine the *inner changes* for the time span whose available quantities need to be updated. They are the ones, which lie between the lower and upper bound dates of the time span (`lower_bound_date <= inner_change_date <= upper_bound_date`).

    4. Determine the entitlement group, whose available quantities will be subtracted from each of the *inner changes*:
        1. Get the group candidates. They are prioritised and sorted as follows:
            1. Entitlement groups where the user of the reservation is member or; **sorted by name ascending**.
            2. General group, all users are member of.
            3. Entitlement groups where the user of the reservation is NOT member of; **sorted by name ascending**.
        2. For each of the group candidates, get the minimum of the available quantities among all the inner changes. This is the maximum possible quantity which can be taken from a group candidate for the whole time-span.
        3. Among the group candidates find the first one, whose maximum available quantity for the time-span is at least 1.
        4. If still no group candidate could be chosen, then fallback to the general group anyway.

    5. For each *inner change* do:
        1. Decrease the available quantity for the selected group candidate by 1.
        2. Assign the reservation to *running reservations* of the selected group candidate.

#### General group

*General group* is a virtual group every customer of an inventory pool is member of. Its available quantity results from model's *total available quantity* minus the sum of all entitled group quantities for the given model and inventory pool.

*Total available quantity* of a model includes items with the following properties:
* `is_borrowable = TRUE`
* `retired IS NULL`
* `parent_id IS NULL`

#### Example

```ruby
module Example
  @model = FactoryBot.create(:model, product: 'Example Model')
  @pool = FactoryBot.create(:inventory_pool)

  @inventory_manager = FactoryBot.create(:inventory_manager,
                                          inventory_pool: @pool,
                                          email: 'inventory_manager@example.com')

  4.times { FactoryBot.create(:item, model: @model, inventory_pool: @pool) }

  @group_1 = FactoryBot.create(:group, inventory_pool: @pool, name: 'Group 1')
  FactoryBot.create(:entitlement, model: @model, entitlement_group: @group_1, quantity: 2)

  @group_2 = FactoryBot.create(:group, inventory_pool: @pool, name: 'Group 2')
  FactoryBot.create(:entitlement, model: @model, entitlement_group: @group_2, quantity: 1)

  @user_A = FactoryBot.create(:customer, inventory_pool: @pool, email: 'user_a@example.com',
                               firstname: 'User', lastname: 'A')
  @group_1.users << @user_A
  @group_2.users << @user_A

  @user_B = FactoryBot.create(:customer, inventory_pool: @pool, email: 'user_b@example.com',
                               firstname: 'User', lastname: 'B')
  @group_2.users << @user_B

  @user_C = FactoryBot.create(:customer, inventory_pool: @pool, email: 'user_c@example.com',
                               firstname: 'User', lastname: 'C')

  # today: Wed, 30 Jun 2027

  @r1 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_A, inventory_pool: @pool,
                           start_date: Date.parse('2027-06-29'), end_date: Date.parse('2027-07-08'))
  @r2 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_B, inventory_pool: @pool,
                           start_date: Date.parse('2027-06-30'), end_date: Date.parse('2027-07-01'))
  @r3 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_C, inventory_pool: @pool,
                           start_date: Date.parse('2027-06-30'), end_date: Date.parse('2027-07-14'))
  @r4 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_A, inventory_pool: @pool,
                           start_date: Date.parse('2027-07-05'), end_date: Date.parse('2027-07-06'))
end

##############################################################

$ Example.instance_eval { @model.availability_in(@pool) } # =>

### binding.pry for initial changes ##########################

$ self.changes # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}

$ exit

### binding.pry after processing @r1 ##########################

$ self.changes.sort.to_h # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}

$ exit

### binding.pry after processing @r2 ##########################

$ self.changes.sort.to_h # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}},
 Fri, 02 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}

$ exit

### binding.pry after processing @r3 ##########################

$ self.changes.sort.to_h # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 02 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Thu, 15 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}

$ exit

### binding.pry after processing @r4 ##########################

$ self.changes.sort.to_h # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 02 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Mon, 05 Jul 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r4 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Wed, 07 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Thu, 15 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}
```

### Use Cases

#### Booking calendar

Given User B wants to reserve one more item of the model, then the booking calendar looks like follows:

<img src="https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/user_b_booking_calendar.png" alt="Image of booking calendar of User B" width="400">

Explanation of the time-clustered quantities:
* Wed, 30 Jun 2027 - Thu, 01 Jul 2027
    * 0 (`in_quantity` for Group 2) + 0 (`in_quantity` for General group `nil`) = 0
* Fri, 02 Jul 2027 - Sun, 04 Jul 2027
    * 1 (`in_quantity` for Group 2) + 0 (`in_quantity` for General group `nil`) = 1
* Mon, 05 Jul 2027 - Tue, 06 Jul 2027
    * 1 (`in_quantity` for Group 2) + 0 (`in_quantity` for General group `nil`) = 1
* Wed, 07 Jul 2027 - Thu, 08 Jul 2027
    * 1 (`in_quantity` for Group 2) + 0 (`in_quantity` for General group `nil`) = 1
* Fri, 09 Jul 2027 - Wed, 14 Jul 2027
    * 1 (`in_quantity` for Group 2) + 0 (`in_quantity` for General group `nil`) = 1
* Thu, 15 Jul 2027 - ...
    * 1 (`in_quantity` for Group 2) + 1 (`in_quantity` for General group `nil`) = 2

The screenshot also contains `@r6` from the [example with a pickup location](#user-content-example-with-a-pickup-location). It takes the item of Group 2 from Fri, 16 Jul 2027 to Thu, 22 Jul 2027, so these days show 1.

#### Model's timeline

The lending and inventory managers can open the timeline for the model. This timeline is kind of a graphical representation of the availability object explained before. The screenshots show its old version, reachable via the "Old Version" button of the timeline.

![Image of model's timeline](https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/model_timeline.png)

One sees within it:
* *Running reservations* for the model.
* Assignments of the reservations to the particular entitlement groups.
* Available total quantities for each day.
* Available quantities of the entitlement groups for each day.
* Properties of the reservations.

### Overbooking

There is a difference between dealing with the availability data in borrow and lending sections. The availability imposes a hard constraint on the former one, but provides only orientation for the latter one. In other words, a customer can only reserve the available quantities provided by the computed values, but a lending manager can do whatever they like and violate the total available quantities of the model or the entitled quantities of the entitlement groups.

#### Soft overbooking

It was described before, how the entitlement groups are prioritised and how a group candidate for the quantity allocation is determined. If there isn't sufficient quantity (at least 1) available in user's entitlement groups or the general one, then one of the other model's entitlement groups is selected, given it has the sufficient quantity available (at least 1).

```ruby
module Example
  @r5 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_C, inventory_pool: @pool,
                           start_date: Date.parse('2027-06-30'), end_date: Date.parse('2027-07-01'))
end

$ Example.instance_eval { @model.availability_in(@pool) } # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r5 (user_C)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
...
}
```

As one can see looking at the respective change date, the new reservation (`@r5`) was assigned to Group 1, which the User C is not member of.

![Image of model's timeline](https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/soft_overbooking_timeline.png)

#### Hard overbooking

If the available quantity (`in_quantity`) for some group and time span is **negative**, then we are dealing with so-called *hard overbooking*. This happens when the total reserved quantity of the model exceeds its *total available quantity*. There are basically 2 possible reasons for that:
1. Some items of the model become excluded from its *total available quantity*, for example by being retired.
2. Lending manager creates reservations for some customer despite of non-available total quantity for some particular time span.

```ruby
module Example
  @model.items.take(2).each do |i|
    i.update! \
      retired: Date.today,
      retired_reason: Faker::Lorem.sentence
  end
end

$ Example.instance_eval { @model.availability_in(@pool) } # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r3 (user_C)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}},
 Fri, 02 Jul 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r3 (user_C)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}},
 Mon, 05 Jul 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r3 (user_C)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r4 (user_A)"]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}},
 Wed, 07 Jul 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r3 (user_C)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r3 (user_C)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}},
 Thu, 15 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>-1, :running_reservations=>[]}}}
```

*Total available quantity* of the model is 2 now. Because quantity of 3 items of the model is already entitled to groups, the *general group* gets -1.

The case of 1st change (Wed, 30 Jun 2027) and 3rd change (Mon, 05 Jul 2027):
* When determining the group candidate for assigning User C's reservation, Group 1 is selected, because it has *theoretically* still quantity of 1 available.
* It is a soft overbooking, that's why the reservation is highlighted with a red border.
* The total available quantities are -1 and highlighted with red for the respective time spans.

![Image of model's timeline](https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/hard_overbooking_timeline.png)

### Self-blocking

The *self-blocking* is a particular problem of the availability calculation dealt with in the context of the customer's booking calendar.

Given:
* The available quantity for a user in a given time span is 2.
* The user has ordered the quantity of 1 for a model in a given time span.  

Under usual circumstances the customer would see available quantity 1 for a given time span. The customer wouldn't be able to increase the quantity to 2. But according to the availability context they can have 2. That's why this particular reservation already created by the user (or more if quantity > 1) have to be excluded from the availability computation in order to resolve the *self-blocking* problem.

### Alternative pickup locations

An inventory pool can offer [alternative pickup locations](Alternative-Pickup-Locations). Items for such a location are brought there by a courier and back to the main warehouse after the return. The time needed for this is configured per inventory pool as transfer buffers, which the availability takes into account.

#### Transfer buffers

* `transfer_buffer_before_pick_up`: days needed to bring an item to the pickup location.
* `transfer_buffer_after_drop_off`: days needed to bring an item back to the main warehouse.

The buffers are counted in **order-processing days**: days whose weekday has order processing enabled and that are not in a holiday without order processing. Other days are skipped without being counted.

They apply only to reservations with an alternative pickup location. For such a running reservation the time span determined in step 1 of the [computation](#user-content-changes-of-available-quantities) is widened:
* The lower bound moves back by the before-buffer, but not before today. If an item is already assigned, the lower bound is today anyway.
* The upper bound moves forward by the after-buffer. In the legacy application this replaces the maintenance period.

#### Example with a pickup location

The pool gets a pickup location, the buffers 2 (before) and 1 (after), and User B a reservation at that location. The pool processes orders from Monday to Friday.

```ruby
module Example
  @pool.update!(enable_alternative_pickup_locations: true,
                transfer_buffer_before_pick_up: 2,
                transfer_buffer_after_drop_off: 1)
  @pickup_location = FactoryBot.create(:pickup_location, inventory_pool: @pool, name: 'Campus North')

  @r6 = FactoryBot.create(:reservation, model: @model, status: :approved, user: @user_B, inventory_pool: @pool,
                           pickup_location: @pickup_location,
                           start_date: Date.parse('2027-07-20'), end_date: Date.parse('2027-07-21'))
end

$ Example.instance_eval { @model.availability_in(@pool) } # =>

{Wed, 30 Jun 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r2 (user_B)"]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 02 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Mon, 05 Jul 2027=>
  {"group_1"=>{:in_quantity=>0, :running_reservations=>["@r1 (user_A)", "@r4 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Wed, 07 Jul 2027=>
  {"group_1"=>{:in_quantity=>1, :running_reservations=>["@r1 (user_A)"]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Fri, 09 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>0, :running_reservations=>["@r3 (user_C)"]}},
 Thu, 15 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}},
 Fri, 16 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>0, :running_reservations=>["@r6 (user_B)"]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}},
 Fri, 23 Jul 2027=>
  {"group_1"=>{:in_quantity=>2, :running_reservations=>[]},
   "group_2"=>{:in_quantity=>1, :running_reservations=>[]},
   nil=>{:in_quantity=>1, :running_reservations=>[]}}}
```

`@r6` runs from Tue, 20 Jul 2027 to Wed, 21 Jul 2027. The before-buffer of 2 order-processing days skips the weekend and moves the start to Fri, 16 Jul 2027. The after-buffer of 1 day moves the end to Thu, 22 Jul 2027, so the next change is on Fri, 23 Jul 2027.

In the timeline, the bar of such a reservation spans both buffers and the name of the pickup location is appended in italics:

![Image of model's timeline with a pickup location](https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/pickup_location_timeline.png)

#### Booking calendar at an alternative pickup location

When the customer selects an alternative pickup location in the booking calendar, a new reservation has to leave room for both buffers too:
* Each day shows the minimum available quantity over the day together with the before-buffer preceding it, and over the day together with the after-buffer following it. So the day can serve both as start and as end date.
* The selected time span is checked from the start date minus the before-buffer to the end date plus the after-buffer.
* The earliest pickup date additionally respects the before-buffer (see [Alternative Pickup Locations](Alternative-Pickup-Locations#availability-calculation)).

Booking calendar of User B with the data of the example, first at the main warehouse (default pickup location `Hauptlager`), then at the alternative pickup location:

<img src="https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/user_b_booking_calendar.png" alt="Image of booking calendar of User B at the main warehouse" width="400"> <img src="https://raw.githubusercontent.com/leihs/leihs_documentation/master/sources/business_logic/availability_example/user_b_booking_calendar_pickup_location.png" alt="Image of booking calendar of User B at an alternative pickup location" width="400">

Differences at the alternative pickup location:
* Fri, 02 Jul 2027 - Mon, 05 Jul 2027: 0 instead of 1, because the before-buffer reaches back to Thu, 01 Jul 2027, when nothing is available.
* Thu, 15 Jul 2027: 1 instead of 2, because the after-buffer reaches Fri, 16 Jul 2027, when the Group 2 item is taken by `@r6`.
* Fri, 23 Jul 2027 - Mon, 26 Jul 2027: 1 instead of 2, because the before-buffer reaches back to Thu, 22 Jul 2027, the last day of `@r6`.

### Factors of influence

Availability computation:
* Replacement interval for late reservations (1 month)
* Maintenance period (DB: `models.maintenance_period`, legacy application only)
* Transfer buffers for reservations with an alternative pickup location (DB: `inventory_pools.transfer_buffer_before_pick_up`, `inventory_pools.transfer_buffer_after_drop_off`), counted in order-processing days (DB: `workdays`, `holidays`)

Customer's booking calendar:
* Open dates of the inventory pool (DB: `workdays`, `holidays`)
* Reservation advance days (DB: `inventory_pools.borrow_reservation_advance_days`)
* Maximum reservation duration (DB: `inventory_pools.borrow_maximum_reservation_duration`)
* Maximal allowed number of visits on workdays (DB: `workdays.max_visits`)
* Selected pickup location: an alternative one adds the transfer buffers (see [Booking calendar at an alternative pickup location](#user-content-booking-calendar-at-an-alternative-pickup-location))
* Available quantities of the customer's entitlement groups and of the general group (see [Initial available quantities of the entitlement groups](#user-content-initial-available-quantities-of-the-entitlement-groups))

### Notes

The changes and timeline screenshots of all the examples can be reproduced locally by:

```
cd legacy
DB_NAME=$DB_NAME_TEST PGDATABASE=$DB_NAME_TEST bin/rspec spec/features/availability_example.feature
```

It prints the changes of each example and saves the timeline screenshots next to the example data in [`leihs_documentation`](https://github.com/leihs/leihs_documentation/tree/master/sources/business_logic/availability_example). The booking calendar screenshots were taken manually in borrow with the same data, in a pool that processes orders from Monday to Friday.
