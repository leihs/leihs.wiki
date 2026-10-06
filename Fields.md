Fields are the location where data gets stored for each item and software license. Some fields map to columns of the `items` table, others store their data in the `properties` column (JSON). In the user interface when editing an item, both appear as input fields on the item edit form, in the legacy inventory as well as in the new inventory app.

# Fields for models
Models have a fixed set of fields describing them, which cannot be customized. Among others, they are:
- **Product:** A real-world product name. Example: Xperia Z2 Tablet
- **Version:** A version number, usually used for software products. Example: 2.5.1.
- **Manufacturer**. Example: Sony.
- **Description:** A long-form text description also shown to customers when ordering/borrowing. Example: Waterproof tablet running CyanogenMod.
- **Technical Details:** Technical description of the item, shown on the detail page when ordering. Example: 12" Screen with vibrant colors, WiFi, GPS.
- **Internal Description:** Shown only to lending and inventory managers. Useful to keep information that customers don't need to see, perhaps written in internal shorthand. Example: Chargers on shelf 2.
- **Important notes for hand over:** Notes specifically for lending managers, prominently displayed during hand over. Example: Don't forget to include Micro-USB cable.
- **Maintenance period**, **Info URL**, **Rental price**.

# Fields for items
Item fields are stored in the `fields` table. There are two kinds:

- **Core fields** are shipped with leihs. Many of them map to a column of the `items` table, e.g.:
  - **Inventory Code:** A unique alphanumeric code identifying this item. Example: INV1234.
  - **Model:** The model (see above) that this item is one of. What actually gets stored in the database is the `model_id`, pointing to the `id` field of the `models` table.

  Core fields cannot be deleted. Only their label and whether they are active can be changed; required core fields must stay active.
- **Dynamic fields** are created by admins. Their data is always stored in the `properties` column of the item.

## Managing fields
Fields are managed by admins in the admin interface under Fields (`/admin/inventory-fields/`). The form of a field offers, among others:

- **Attribute:** the name under which the data is stored (see `attribute` below). It also determines the unique ID of the field and cannot be changed later.
- **Label**, **Type**, **Group**, **Target** (items, licenses or both).
- **Active:** inactive fields don't show up on the item edit form.
- **Enabled for packages**, **Editable by owner only** and **Minimum role required for view** (see `permissions` below).
- **Values** and **Default** for selection fields.

A dynamic field can be deleted if it is not required and no item uses it.

A new field is disabled in all inventory pools. Inventory managers enable or disable fields for their own inventory pool (`/admin/inventory-pools/:id/fields`); the disabled fields of a pool are stored in the `disabled_fields` table.

## Field definitions

Internally, each field consists of an `id`, `active`, `position`, `dynamic` and its definition `data`, which is a JSON object, e.g.:

```json
{
	"label":"Inventory Code",
	"attribute":"inventory_code",
	"required":true,
	"permissions": { "role":"inventory_manager", "owner":true },
	"type":"text",
	"group":null
}
```

## Available keys and values

These are the keys used in field definitions. Dynamic fields can only use `attribute`, `default`, `forPackage`, `group`, `label`, `permissions`, `target_type`, `type` and `values`; the other keys are used by core fields.

Key | Type | Description
--- | --- | ---
attribute | String or Array | Which DB column or properties key the data is saved in
currency | Boolean | Format the value as a currency
data_dependency_field_id | Field ID | What data to use for a composite field
default | Any | What default value to use for this field
display_attr, display_attr_ext | String | Attributes of a search result to display (autocomplete-search)
exclude_from_submit | Boolean | The value is not sent when saving the item
extensible, extended_key | Boolean, Array | New values can be entered (e.g. a new supplier), sent under the key `extended_key`
forPackage | Boolean | Whether this field also appears on a package's edit form (not just items or licenses)
form_name | String | Name of the form parameter (autocomplete-search)
group | String | Group of interface elements to add this field to, or null for no grouping
item_value_label, item_value_label_ext | Array | Path to the value displayed for the item (e.g. the model's product and version)
label | String | The human-friendly label that appears for this field on the inventory editor
permissions | Hash | Hash of permissions and ownership restrictions
required | Boolean | If true, field must be filled in in order to save the item
search_attr | String | Name of the search parameter (autocomplete-search)
search_path | String | Resource to search in (autocomplete-search)
target_type | String | Restrict the field to physical items or software licenses
type | String | Type of the field
value_attr | String | Attribute of a search result to store (autocomplete-search)
values | Array | An array of hashes of values and their labels that are available for this field
values_url, values_dependency_field_id | String, Field ID | Load the values of an autocomplete field from a URL, depending on another field
visibility_dependency_field_id | Field ID | The field only appears if the field of the given id has the value specified by `visibility_dependency_value`
visibility_dependency_value | String or Array | Combine with `visibility_dependency_field_id` to make a field only appear when another field has a certain value


### attribute

`attribute` specifies where data in this field is saved.

Core fields may save into a column of the `items` table:

```json
"attribute" : "inventory_code"
```

Dynamic fields always save into the `properties` column, using this array notation:

```json
"attribute" : ["properties", "name_of_property"]
```

The ID of a dynamic field is derived from it, e.g. `properties_name_of_property`. Use only lowercase letters a to z, digits and the underscore.

Data stored in an attribute is never destroyed, even if a field is deactivated or disabled.

### permissions

A hash telling leihs who is allowed to do what on this field. There are two keys that you can specify:

* **role**: Defines which role a user needs to have (at least) to see and edit this field. One of `lending_manager`, `inventory_manager`. Users with a lower role don't see the field at all.
* **owner**: Whether the user's inventory pool needs to be the owner of this item in order to change this field. Otherwise they get a read-only field.

By default, new fields have the role `lending_manager` and `owner` set to `false`. An example permissions definition looks like this:

```json
"permissions" : { "role":"inventory_manager", "owner" : true }
```

### type

Type determines the datatype of the field. The following types are supported:

* **attachment**: File attachments.
* **autocomplete-search**: A search field that autocompletes its selection by searching on a specific URL. Requires `search_path`, `search_attr`, `value_attr`, `display_attr` to be defined.
* **autocomplete**: An autocomplete field that allows searching in a list of values defined in the `values` array.
* **checkbox**: A group of checkboxes with values defined in the `values` array.
* **composite**: A widget that allows assigning quantities and strings to count down from a value specified in a dependent field. Slightly more complex, therefore [explained on a separate page](Composite-field-type)
* **date**: A date picker.
* **radio**: A group of radio buttons with values defined in the `values` array.
* **select**: A dropdown menu that shows values you can predefine. Requires `values` to be defined.
* **text**: Plain text, stored in UTF-8. Presented as a normal input box (single-line)
* **textarea**: Plain text, stored in UTF-8. Presented as a multi-line text area.

New fields can only be of type `text`, `textarea`, `date`, `select`, `radio` or `checkbox`; the other types are used by core fields only.


### target_type

Either `item` to make the field only appear on edit forms for physical items or `license` to appear only for software licenses. Not setting `target_type` at all makes fields appear on both items and software licenses.

### values

When you use field types that provide a selection, such as `select`, `checkbox` or `radio`, you need to specify which selections are possible. That's done through the `values` array. An example:

```json
"values" : [
  {
    "label": "Free",
    "value": "free"
  },
  {
    "label": "Single Workplace",
    "value": "single_workplace"
  },
  {
    "label": "Multiple Workplace",
    "value": "multiple_workplace"
  },
  {
    "label": "Site License",
    "value": "site_license"
  },
  {
    "label": "Concurrent",
    "value": "concurrent"
  }
]
```

This describes the types of software licenses available. Users see the label in the user interface, what's stored in the database is the value.

### default

The default value of a field. If the user picks nothing and enters nothing, this value is picked for them. For new fields, a default is required for `select` and `radio` and not allowed for the other types. Make sure the value actually exists in the field's values.

Example:

```json
"default":"free"
```

This would set the value of this field to the string "free" by default.

# Built-in arrays of values

Some core fields use one of the following names in place of a `values` array:

 * `all_buildings`: A list of all buildings as configured in the `buildings` table.
 * `all_inventory_pools`: A list of all inventory pools in the system, sorted alphabetically.
 * `all_suppliers`: A list of all suppliers in the system, sorted alphabetically.
 * `all_currencies`: A list of all currencies known to the system, sorted alphabetically.

These names are resolved by the legacy inventory; the new inventory app provides the values of these fields itself.
