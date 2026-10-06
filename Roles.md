# Admin

Admins take decisions that affect the entire system, but they don't take part
in lending or inventory management. This is instead delegated to specialized
managers. There are two admin roles: _leihs-Admins_ and _System-Admins_.
Every System-Admin is also a leihs-Admin.


## Leihs-Admins

* Create and edit users.
* Create and edit groups.
* Associate users to groups.
* Associate users (or groups) to `authentication_systems`.
* Create, edit and delete inventory pools.
* Assign roles (up to inventory manager) to users and groups in any inventory pool.
* Change any inventory pool's settings.
* Manage global mail templates, categories, inventory fields, buildings, rooms and suppliers.
* View statistics and export the inventory.
* Change miscellaneous settings and languages.
* Manage their own API tokens.

Leihs-Admins cannot edit, delete or promote System-Admins, nor edit users or
groups that are protected for System-Admins.

## System-Admins

* Manage `authentication_systems`.
* View the audited changes and requests.
* Change email (SMTP, Microsoft 365) and system & security settings.
* Manage the API tokens of other users.
* Grant or revoke System-Admin status and edit users and groups protected for System-Admins.


# Inventory pool roles

Within an inventory pool a user has one of the following roles, each including
the permissions of the previous one:

customer < entitlement group manager < lending manager < inventory manager

A role can be granted directly or through a group. If a user gets roles in the
same pool both ways, the higher one applies.

# Inventory manager

Inventory managers are the people responsible for procurement/purchases, they are the ones that create and maintain the inventory inside leihs. They can:

* Change their own inventory pools' settings, including holidays, workdays and mail templates.
* Enable or disable inventory fields for their own inventory pools.
* Give users access to their inventory pools, up to "inventory manager" permission.
* Create and edit models, items, packages, software, licenses, options and templates. They can set their items to "inventory relevant".
* Move items to another inventory pool in which they are also inventory manager.

# Lending manager

Lending managers take care of the everyday work of handing over and taking back items and printing lending contracts. They can:

* Give users access to their inventory pools, up to "lending manager" permission.
* Create user groups inside their inventory pools.
* Manage [delegations](Delegations) and suspend users in their inventory pools.
* Approve or reject orders.
* Take back and hand over orders.
* Print contracts. If the inventory pool setting "print contracts" is enabled, the contract opens automatically after a hand over.
* Create models, options, software and templates.
* View their inventory pools' settings (read-only).

Lending managers can only edit those item fields whose permissions allow it. With the default field configuration this means they cannot create items.

# Entitlement group manager

Entitlement group managers can process orders, but they cannot perform hand overs or take backs, this is the responsibility of the lending manager. They can:

* Approve, reject and edit orders. Unlike lending managers they cannot force-approve or overbook.
* Verify orders. Entitlement groups can be marked as "verification required". An order is "to be verified" if its user is a member of such a group and it contains models the user may borrow through that group. Approving such an order also verifies it ("Verify + approve order").
* View the inventory (read-only) and export it as CSV/Excel.
* View and print contracts, value lists and picking lists.

In the order and contract lists, entitlement group managers only see orders from members of verification-required groups. By default only those to be verified are shown; unticking "To be verified" shows all of them. Lending managers by default see only orders that don't require verification ("No verification required"). This is a list filter only; entitlement group managers can still approve any order in their inventory pool.

# Customer (User)

Normal users only see the lending part of the system. They can:

* See what models they have access to, browse through the model list like through an online store.
* Mark models as favorites.
* Add models to their order, also by applying templates.
* Submit, cancel and repeat orders.
* Act on behalf of a [delegation](Delegations) they are a member of. A delegation itself can be a customer of an inventory pool.
* List their orders and reprint their contracts.
* See their own suspensions.

In addition to the above roles a user may additionally have access to the procurement module as one of the following roles:

## Roles in Procurement Module

The procurement roles are independent of leihs-Admins and the inventory pool roles.

### Procurement Admin

Procurement Admins are responsible for setting up the procurement module. They:

* Create budget periods
* Create requesters and assign them to organizational units
* Create main categories and categories, set budget limits and authorize the respective inspectors and viewers
* Change the procurement settings
* Appoint other procurement admins (the first one is created during the initial setup)

### Procurement Inspector

Procurement Inspectors approve requests pertaining to the categories they are assigned to. They:

* Review and approve procurement requests
* Modify certain attributes of the procurement requests
* Organize requests with respect to the different categories (moving a request to a category they don't inspect resets the inspection fields)
* Manage the viewers and templates of their categories
* See all requests, not only those of their categories

Inspectors (and admins) can create requests in the name of particular requesters only if they are requesters themselves.

### Procurement Viewer

Procurement Viewers simply review (read-only) requests pertaining to the categories they are assigned to.

### Procurement Requester

Procurement Requesters create requests for particular categories and their organizational units. They:

* Create requests during the requesting phase
* Edit and delete their own requests during the requesting phase

The organizational unit of a request is always the one of its requester.
