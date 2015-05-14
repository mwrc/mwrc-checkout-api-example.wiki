#Shipping Option Object

####Description
The shipping options available for a given order. These objects are returned in an array in the [create cart] (https://github.com/mwrc/mwrc-checkout-api/wiki/Create-Shopping-Cart) response.

####Attributes
Name|Type|Description
---|---|---|---
shipping_method_group_id|integer|The internal shipping method group identifier used by MWRC
shipping_method_id|integer|The internal shipping method identifier used by MWRC
raw_value|integer|The shipping amount for this shipping option without formatting
shipping_method_group_name|string|The description for the shipping option
shipping_amount|string|The shipping amount for this shipping option with formatting
misc_notes|string|Misc. notes

#### Example Object
```
{
    "shipping_method_group_id": 21,
    "shipping_method_id": 7,
    "raw_value": 0,
    "shipping_method_group_name": "Economy/Ground",
    "shipping_amount": "$0.00",
    "misc_notes": ""
}
```