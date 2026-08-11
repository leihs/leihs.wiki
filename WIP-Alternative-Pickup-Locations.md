# Alternative Pickup Locations

> **Note**: This feature is not implemented yet. This page describes the planned specification.

An inventory pool has one main warehouse, which is the default pickup location. Most items are borrowed from there. Users can, however, choose a different, alternative pickup location instead. A pool can have several such alternative pickup locations.

If a user requests an alternative pickup location, the lending managers hand the ordered items to an internal courier, who transfers them to the requested pickup location within a configurable buffer time. This transfer time must be factored into both the pickup date calculation and the loan period. When an item is returned at an alternative pickup location, the staff there hand it back to the courier, who returns it to the main warehouse.

## Admin Section

- Two new inventory pool settings entities for the buffer time:
  - `transfer_buffer_before_pick_up` (number, e.g. 3) — buffer time for transferring the item to the pickup location
  - `transfer_buffer_after_drop_off` (number, e.g. 3) — buffer time for transferring the item back to the main warehouse
- If left empty, the value defaults to 0.
- The buffer times only apply to alternative pickup locations, not to the main warehouse itself.

![Admin pool alternative pickup locations](images/pickup-locs-12-admin.png)

**Alternative pickup locations**

- Each inventory pool can define one or more pickup locations.
- Pickup locations are managed as their own entities, similar to user groups.
- The address and other details of a pickup location are entered in a separate text field when creating it, and shown in the pool description in the borrow area.
- Pickup locations don't have their own open-dates settings. The inventory pool's own open-dates settings (`workdays`, `holidays`, etc.) apply automatically to all of its alternative pickup locations.

## Inventory Section

- New field on the model: **transportable**, meaning "items of this model can be shipped by courier."
- Logic: this field is enabled by default. If items of a model cannot be transported by courier, the checkbox is disabled.
- If no alternative pickup locations are defined then this field is not displayed.

![Legacy inventory form field (is transportable)](images/pickup-locs-06-legacy-inventory-transportable-field.png)

![New inventory form field (is transportable)](images/pickup-locs-07-new-inventory-transportable-field.png)

## Borrow Section

**Catalog**

- Users can select an inventory pool and a pickup location in the main catalog, so they only see models from that pool which are transportable.
- The catalog filter is extended with a pickup location selector, dependent on the selected pool.
- Depending of the selected pool and its respective pickup location and the desired reservation dates the available models are listed accordingly (taking in account the buffer settings mentioned above).

![Borrow catalogue filter](images/pickup-locs-02-borrow-catalogue-filter.png)

**Booking Calendar**

The calendar shows the pickup location chosen in the catalog filter, or lets the user choose it directly in the calendar. The earliest possible pickup date and the availability of a model depend on the chosen pickup location — main warehouse or alternative pickup location.
- Pickup locations are listed alphabetically.
- By default, the user sees the main warehouse selected in the filter and in the calendar, unless they have already made a choice.
- If a model is not transportable and cannot be picked up at an alternative location, this is indicated to the user in the calendar.
- If no pool has any alternative pickup locations defined, no pickup location selector is offered in the catalog filter or the calendar.
- Information about alternative pickup locations, such as opening hours or address, is shown under the "Inventory Pools" menu item.
- If an item is picked up at the main warehouse, it must also be returned there. This is not enforced by the application, so a corresponding note is shown to the user in the borrow section.

![Calendar info (model not transportable)](images/pickup-locs-05-calendar-not-transportable.png)

![Borrow inventory pools information page](images/pickup-locs-03-inventory-pools-info-page.png)

**Availability calculation**

- The buffer time *before* pickup is always calculated from the order date. For example, if an order comes in on May 15 and the buffer time is 3 days, the item can be picked up at the earliest on May 18 (May 15/16/17 count as buffer days).
- The same applies to the buffer time *after* drop-off. If an item is returned on May 15, the buffer time runs May 15/16/17, and the item becomes available again on May 18.
- **Pickup date**: the later of the two values `borrow_reservation_advanced_days` and `transfer_buffer_before_pick_up` determines the earliest possible pickup date. For example, if `borrow_reservation_advanced_days` is 1 and `transfer_buffer_before_pick_up` is 2, the item can be picked up at the earliest the day after tomorrow, not tomorrow.
- The `orders_processed` setting must still be respected.
- If the main warehouse is selected, only `borrow_reservation_advanced_days` applies, as before.

**Cart**

The pickup location is shown in the cart.

![Borrow basket](images/pickup-locs-01-borrow-basket.png)

**Orders**

Once an order has been submitted, it shows the pickup location, or just the inventory pool if no alternative pickup location was chosen.

![Borrow orders overview](images/pickup-locs-04-borrow-orders-overview.png)

## Lending Section

### Pick up & Hand-over

- If an alternative pickup location was chosen, it is shown on the line in the order and in the hand-over view.
- Items to be shipped are retrieved from the warehouse and scanned.
- Lending managers check a "handed to courier" checkbox on the relevant item line in the hand-over view. This lets other lending managers see that the item has already been handed to the courier. The checkbox state persists across a page refresh.
- Lending managers print the pick list for these items; the pick list now also includes the pickup location.
- Items are handed to the courier. No contract is created at this point.
- Once items arrive at the pickup location and are handed to the user, the contract is created by the staff there.

![Lending handover](images/pickup-locs-08-lending-handover.png)

![Lending handout item](images/pickup-locs-10-lending-handout-item.png)

![Lending equipment list](images/pickup-locs-09-lending-equipment-list.png)

### Drop off & Return

- The user returns the item at a location of their choice.
- If an item is returned at an alternative pickup location, staff there scan it and check the "handed to courier" checkbox on that line. Setting the checkbox has the following effects:
  - In the order, in the borrow area, the item is shown as "returned."
  - No further reminder email is sent to the user.
  - The item isn't available yet, since it has not yet been taken back into the main warehouse.
- Nice to have: multiple item lines can be selected at once to set the "handed to courier" checkbox.
- Once the item arrives at the main warehouse, lending managers take it back as usual.

![Lending takeback](images/pickup-locs-11-lending-takeback.png)

### Timeline

- The timeline shows lending managers the pickup date chosen by the user, as well as the return date chosen by the user plus the buffer time, when an alternative pickup location is used.
