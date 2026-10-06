A composite is a rarely used [field](Fields) type in leihs, because it's very specialized. A composite field looks like this:

![An example of what a composite field looks like](images/composite_field.png)

In this example there are actually two fields, *Total quantity* with field ID `properties_total_quantity` and *Quantity allocations* with field ID `properties_quantity_allocations`.

The *Quantity allocations* field will count down from the value set in *Total quantity*. You can use this to micro-manage fixed allocations of something that is available multiple times. In a typical leihs instance, concurrent software licenses are managed this way: each allocation has a quantity (usually 1) and a free text, labeled "Location" in the form, typically used for the name of the person who received this license. The text is stored under the key `room` of an allocation.

Of course software licenses can also be borrowed like physical items, so in case of a non-concurrent license (a single seat license), that would be preferred to using the quantity allocation composite field.

The composite type is only used by this built-in (core) field; it cannot be chosen for new fields. The two field definitions are:

```json
{
  "label": "Total quantity",
  "attribute": ["properties", "total_quantity"],
  "type": "text",
  "target_type": "license",
  "permissions": {"role": "inventory_manager", "owner": true},
  "group": "General Information"
}

{
  "label": "Quantity allocations",
  "attribute": ["properties", "quantity_allocations"],
  "type": "composite",
  "target_type": "license",
  "permissions": {"role": "inventory_manager", "owner": true},
  "visibility_dependency_field_id": "properties_total_quantity",
  "data_dependency_field_id": "properties_total_quantity",
  "group": "General Information"
}
```

