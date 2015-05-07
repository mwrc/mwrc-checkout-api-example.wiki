#Item Object

####Description
Shopping cart item object. Send an array of these objects to the create cart endpoint.

####Attributes
Name|Type|Default|Description|Required
---|---|---|---|---
product_id|string|0|The unique product identifier from the MWRC system|Yes *
exact_product_id|string|0|The unique exact product identifier from the MWRC system|Yes *
full_sku|string||The products full_sku in the MWRC system|Yes *
quantity|number||Quantity to add to cart|Yes
force_add|boolean|false|If set to true, this item will be added to the shopping cart even if the item already exists.|No

###### Notes
* *If product_id has a value exact_product_id is required also. If product_id and exact_product_id are empty, a full_sku value is required

* Price does not need to be passed as the price of the item is determined by the price stored in the MWRC catalog.

#### Example Object

```
{
    "product_id": 0,
    "exact_product_id": 0,
    "full_sku": "XYA123-098",
    "quantity": 1,
    "force_add": false
}
```