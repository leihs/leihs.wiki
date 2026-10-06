## Properties

A delegation is a special type of user, so-called *impersonal* user. It is basically a group of normal users. Examples are: study course, exposition, specific space, etc. A delegation has only a name; it has no email, login or password and cannot sign in.

A delegation shares many properties with a normal user like:
* Access rights for inventory pools
* Reservations
* Orders
* Contracts
* Etc.

These are the most important specifics:
* **Inventory pools**
  * A delegation is created inside an inventory pool and automatically becomes a customer of it.
  * It can be added to further inventory pools, unless it is *pool protected*.
  * Delegations are not part of the automatic "all users" group.
* **Responsible user**
  * Every delegation must have a responsible user.
  * It is a normal user acting as a kind of last liable instance. It cannot be a delegation.
  * This user is always also a member of the delegation themselves and cannot be removed as a member.
* **Members**
  * Arbitrary number of normal users, added either directly or through groups.
  * Any of the members can place an order, pick up and return stuff in the name of a delegation. They can be different from each other.
* **`delegated_user_id` property of a reservation**
  * Every reservation created in the name of a delegation carries a special property of `delegated_user_id` which stores the information about which member of a delegation has created this or that reservation.
  * An order or a contract has only one delegated user.

## Management

Delegations are created and edited in the admin app, inside the respective inventory pool. This can be done by admins or by the lending managers of that inventory pool. Members, groups and the responsible user are managed there as well.

Deleting a delegation removes it from the current inventory pool only. The delegation itself is deleted once it has no access to any inventory pool anymore and no contracts or reservations refer to it.

A user who is the responsible user of a delegation cannot be deleted. Another responsible user has to be set for the delegation first.

## Borrowing

Members switch to the delegation in the borrow app and then act in its name. Membership is checked on every request.

## Emails

Order emails and reminders (e.g. overdue, deadline soon) are sent to the member who created the reservations (delegated user). If there is none, they are sent to the responsible user.

## Suspensions

* A delegation can be suspended per inventory pool.
* Automatic suspension for late returns applies to the delegation, not to the member.
* An order cannot be approved if the delegated user is suspended.

## Example

Given is:
* A delegation "D" with 4 members: "M1", "M2", "M3" and "M4".
* Member "M4" as the responsible user of the delegation "D".
* Delegation "D" is customer of inventory pool "IP".
* Lending manager "LM" for inventory pool "IP".

Steps:
1. Member "M1" switches to delegation "D" in the borrow app, creates a couple of reservations and places an order in the name of the delegation "D". All reservations of the order have "M1" as the `delegated_user_id`.
2. Lending manager edits the order and adds another reservation to it. This new reservation gets "M1" as its `delegated_user_id` as well.
3. Lending manager approves the order.
4. Lending manager adds yet another reservation to the hand over of the delegation "D". This reservation gets the delegation's responsible user "M4" as its `delegated_user_id`.

   NOTE: This reservation does not belong to any order of the delegation "D" that's why the responsible user is chosen as the creator of the reservation in the name of the delegation "D".
5. Member "M2" picks up the stuff in the name of the delegation "D". The lending manager selects "M2" as the contact person in the hand over dialog, which sets "M2" as the `delegated_user_id` of all reservations of the contract. The contract shows the delegation "D" as borrower, with "M2" as contact person. "M2" signs the contract.
6. Member "M3" returns the stuff in the name of the delegation "D".

## Implementation details

* Delegations are stored in the `users` table, where `users.delegator_user_id IS NOT NULL` (responsible user).
* Delegation members are available through the `delegations_users` view. It combines direct members (`delegations_direct_users`) and members through groups (`delegations_groups` joined with `groups_users`). Inserts and deletes on the view go to `delegations_direct_users`; members through groups cannot be removed this way.
* `reservations.delegated_user_id` carries the information about a specific member of the delegation as its creator.
* A contract has no delegated user of its own; it is derived from its reservations.
