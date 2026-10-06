## Timer

Reservations in the basket (cart) of the borrow app are reserved for the user only for a limited time. The timeout is configured in the admin interface under Settings → Misc (`settings.timeout_minutes`, default 30 minutes). The main idea is to release the reserved quantities of inactive users for the possible reservations of other (active) users.

A basket reservation counts for availability as long as it was updated less than `timeout_minutes` ago. The cart shows a countdown and a warning once the time has expired.

The timer is reset (all unsubmitted reservations of the user get `updated_at = now()`) when the user

* changes the view in the borrow app,
* adds, edits or deletes reservations in the cart,
* adds a model to the cart or applies a template,
* clicks the reset button of the countdown in the cart.

A user has thus *theoretically* unlimited time to make and submit an order.

Each time the timer is reset or the cart is loaded, the reservations of the cart are validated. Reservations that are no longer available, or whose combination of dates and inventory pool has become invalid, are marked as invalid. An order cannot be submitted as long as it contains invalid reservations; the user must edit or delete them first.

Expired basket reservations are not deleted; they are just not considered for availability anymore.

## Examples

The following examples shall illustrate the idea:

### No reservation by other user after timeout

1. User 1 makes a reservation for a model. The timer gets reset to 30 minutes.
2. User 2 tries to reserve the same model, but it is not available to them (it is in the basket of user 1).
3. User 1 does not perform any activity for 1 hour. In the meantime, the timer reaches 0 and so the reserved quantity of the model is freed for use of other users. The cart of user 1 shows that the time has expired.
4. But as nobody made a reservation for the model after its reserved quantity was released from user 1, user 1 can continue and the timer gets reset to 30 minutes again. The reservation for the model still in the basket gets reserved for them again automatically.

### Reservation by other user after timeout

1. User 1 makes a reservation for a model. The timer gets reset to 30 minutes.
2. User 2 tries to reserve the same model, but it is not available to them (it is in the basket of user 1).
3. User 1 does not perform any activity for 1 hour. In the meantime, the timer reaches 0 and so the reserved quantity of the model is freed for use of other users. The cart of user 1 shows that the time has expired.
4. After the timeout of user 1, user 2 spots their chance and makes a reservation for the model.
5. When user 1 continues, the reservation for the model is marked as invalid in the cart. User 1 cannot submit the order until they edit (e.g. change the dates) or delete this reservation.
