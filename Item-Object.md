#Item Object

####Description
Shopping cart item. Send an array of these objects to the create cart endpoint.

####Attributes
Name|Type|Default|Description|Required
---|---|---|---|---
product_id|string|0|The phone numbers country code|Yes
exact_product_id|string|0|The phone numbers area code|Yes
full_sku|string|||The base phone number|Yes
quantity|number|||Yes
unit_price|number|||Yes
unit_price_discount|number|||No
price|number|||Yes
force_add|boolean|false||No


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