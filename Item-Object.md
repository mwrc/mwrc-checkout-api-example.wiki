#Item Object

####Description
Shopping cart item object. Send an array of these objects to the create cart endpoint.

####Attributes
Name|Type|Default|Description|Required
---|---|---|---|---
product_id|string|0||No*
exact_product_id|string|0|The phone numbers area code|No*
full_sku|string|||No*
quantity|number|||Yes
unit_price|number|||Yes
unit_price_discount|number|||No
price|number|||Yes
force_add|boolean|false||No

** *If product_id has a value exact_product_id is required also. If product_id and exact_product_id are empty, a full_sku value is required **

#### Example Object

```
{
    "product_id": 0,
    "exact_product_id": 0,
    "full_sku": "T6322274",
    "quantity": 1,
    "unit_price": 139.95,
    "unit_price_discount": 0,
    "price": 139.95,
    "force_add": false
}
```