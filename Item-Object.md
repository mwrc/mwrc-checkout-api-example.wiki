#Item Object

####Description
Shopping cart item object. Send an array of these objects to the create cart endpoint.

####Attributes
Name|Type|Default|Description|Required
---|---|---|---|---
product_id|string|0|The unique product identifier from the MWRC system|No*
exact_product_id|string|0|The unique exact product identifier from the MWRC system|No*
full_sku|string||The products full_sku in the MWRC system|No*
quantity|number||Quantity to add to cart|Yes
unit_price|number||Unit price of the product|Yes
unit_price_discount|number||Product unit price after discount|No
price|number||Line item price. unit_price * quantity|Yes
force_add|boolean|false|If set to true, this item will be added to the shopping cart even if the item already exists.|No

*If product_id has a value exact_product_id is required also. If product_id and exact_product_id are empty, a full_sku value is required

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