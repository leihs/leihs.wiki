# Alternative Pickup Locations

An inventory pool has one main warehouse, which is the default pickup location. A pool can additionally define alternative pickup locations. Users can choose one of them when ordering.

For a reservation with an alternative pickup location, lending managers hand the items to an internal courier, who brings them to that location. Items returned there go back to the main warehouse the same way. The transfer times are configured per pool as buffers and are factored into the earliest pickup date and into availability.

## Terms

- **Pool switch**: the pool setting `enable_alternative_pickup_locations`. Almost everything below only applies when it is on.
- **Transportable**: a model flag meaning "items of this model can be shipped by courier".
- **Courier line**: a reservation line with an alternative pickup location, of a transportable model, in a pool with the switch on.

## Admin

Settings live in the pool's **Pickup Locations** tab (`/admin/inventory-pools/:id/pickup-locations/`). An info box notes that pickup locations have no opening times of their own: the pool's workdays and holidays apply to all of them.

Pool settings:

| Setting | Default | Meaning |
|---|---|---|
| Enable Alternative Pickup Locations | off | Turns the feature on for the pool. Can only be turned on if at least one active pickup location exists. |
| Default Pickup Location Name | `Hauptlager` | Name of the main warehouse, shown in borrow, mails and on the picking list when no alternative location is chosen. |
| Transfer Buffer Before Pick-up (days) | 1 | Days needed to bring an item to the pickup location. |
| Transfer Buffer After Drop-off (days) | 1 | Days needed to bring an item back to the main warehouse. |

Buffers are counted in order-processing days (see [Availability calculation](#availability-calculation)) and only apply to reservations with an alternative pickup location.

Pickup locations:

- Fields: **Name** (required), **Description** (free text, e.g. address and opening hours, shown on the pool page in borrow), **Active**.
- A location cannot be deactivated while it is used by submitted, approved or signed reservations.
- A location cannot be deleted once any reservation has used it; deactivate it instead.
- Only active locations are offered to users.

Inventory managers and admins can edit; lending managers have read access. Pickup locations are also available through the [Admin API](Admin-API) (`/admin/inventory-pools/:id/pickup-locations/`).

![Admin pool pickup locations](images/pickup-locs-12-admin.png)

## Inventory

The model and software forms (legacy and new inventory) have a checkbox **Model is transportable** / **Software is transportable** with the hint "Ordering at alternative pickup locations possible".

- Shown only when the pool switch is on.
- Checked by default for new models.
- Non-transportable models can only be picked up and returned at the main warehouse.

![Legacy inventory form field (is transportable)](images/pickup-locs-06-legacy-inventory-transportable-field.png)

![New inventory form field (is transportable)](images/pickup-locs-07-new-inventory-transportable-field.png)

## Borrow

Alternative pickup locations of a pool are offered only if the pool switch is on and the pool has at least one active location.

**Catalog**

- The pool filter lists each pool's pickup locations below the pool.
- Selecting a pickup location filters by its pool and shows only transportable models.
- The selected location is preselected when ordering a model.

![Borrow catalogue filter](images/pickup-locs-02-borrow-catalogue-filter.png)

**Order panel (booking calendar)**

- A **Pickup location** select is shown if the selected pool offers alternative locations and the model is transportable.
- The first option is the main warehouse, labelled with the pool's default pickup location name. Alternative locations follow, sorted by name.
- The main warehouse is selected unless a location was preselected from the catalog filter or the edited cart line.
- If the preselected location is not available for the model or pool, a warning is shown and another choice must be made.
- For non-transportable models a note says: "Pickup and return only possible at the main location of the inventory pool."
- A link leads to the pool page with details about the locations.
- With an alternative location selected, the calendar's availability and earliest pickup date take the buffers into account.

![Calendar info (model not transportable)](images/pickup-locs-05-calendar-not-transportable.png)

**Inventory pools page**

The pool page lists the active alternative pickup locations with name and description under "Alternative pickup locations".

![Borrow inventory pools information page](images/pickup-locs-03-inventory-pools-info-page.png)

**Cart and orders**

- The pickup location is stored per reservation line, so one order can contain lines for different locations.
- Cart lines show the pickup location, or the pool name for main-warehouse lines.
- Order details show the pickup location, or the default pickup location name.
- A line whose item was handed to the courier on return (see [Drop-off and take-back](#drop-off-and-take-back)) is shown as "Returned" and no longer counts as overdue.

![Borrow basket](images/pickup-locs-01-borrow-basket.png)

![Borrow orders overview](images/pickup-locs-04-borrow-orders-overview.png)

## Availability calculation

Buffers are counted in **order-processing days**: days whose weekday has order processing enabled and that are not in a holiday without order processing.

**Earliest pickup date** at an alternative location:

- The larger of `borrow_reservation_advance_days` and `transfer_buffer_before_pick_up` processing days are counted, starting with today if today is a processing day.
- The resulting date must be an open day; otherwise the next open day is used.
- Example, all days processing days: order on May 15, buffer 3 → May 15/16/17 are buffer days → earliest pickup May 18.
- At the main warehouse only `borrow_reservation_advance_days` applies.

**Blocking existing reservations**, only for reservations with an alternative pickup location:

- Before pickup: the start date moves back by the before-buffer, as long as no item is assigned yet.
- After drop-off: the end date moves forward by the after-buffer. This replaces the model's maintenance period for these reservations.
- The courier checkboxes don't affect availability. A returned item becomes available again only after the regular take-back at the main warehouse.

See also [Availability](Availability).

## Lending

Courier lines are marked in orange with **Pickup location: \<name\>** on order lines, in the booking calendar dialog, in hand-over and in take-back. The orders list marks orders with an alternative pickup location by a truck icon.

### Hand-over

- Courier lines with status approved have a **Handed to courier** checkbox. Checking it records the time and the lending manager; it can be unchecked again.
- Each date group has a **Select all** for the courier checkboxes.
- Only users with at least the lending manager role can set it.
- The checkbox is informational. No contract is created, and hand-over works as usual once the user picks up the items at the location.
- The picking list has a **Pickup location** column (alternative location or default pickup location name).
- When changing dates in the booking calendar dialog, a start date before the earliest possible pickup date shows a warning ("Start date is too soon for the pickup location's transfer buffer") but is not blocked.

![Lending handover](images/pickup-locs-08-lending-handover.png)

![Lending handout item](images/pickup-locs-10-lending-handout-item.png)

![Lending picking list](images/pickup-locs-09-lending-equipment-list.png)

### Drop-off and take-back

- Courier lines with status signed have a **Handed to courier** checkbox in take-back, also with **Select all**. Staff at the pickup location check it when the user returns the item there.
- Effects of checking it:
  - Borrow shows the line as returned.
  - Automatic overdue and deadline-soon reminders, and automatic suspension, skip the line.
  - The item stays unavailable; the contract stays open.
- Once the item arrives at the main warehouse, lending managers take it back as usual.

![Lending takeback](images/pickup-locs-11-lending-takeback.png)

### Timeline

For reservations with an alternative pickup location, the timeline bar spans the reservation plus both buffers, and the location name is appended in italics.

## Mail templates

Each reservation in the `reservations` loop has `l.pickup_location_name`: the alternative pickup location's name, or the pool's default pickup location name. It is available in the order and user templates (received, submitted, approved, rejected, remind, deadline soon). The default templates don't use it.
