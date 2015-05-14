#Order Totals Object

####Description
The object contains order summary amounts. Subtotal, Shipping, Tax, Total

####Attributes
Name|Type|Description
---|---|---|---
subtotal|object|A [subtotal object](/mwrc/mwrc-checkout-api/wiki/Subtotal-Object)
shipping|string|The total shipping amount formatted
shipping_raw|integer|The total shipping amount without formatting
tax|string|The total shipping amount formatted
tax_raw|integer|The total shipping amount without formatting
grand_total|string|The order total amount formatted
grand_total_raw|integer|The order total amount without formatting

#### Example Object
```
{
    "subtotal": {
        "0": {
            "raw": 984.7,
            "formatted": "$984.70"
        },
        "brand": {
            "294925": 984.7
        },
        "licensee": {
            "294927": 984.7
        },
        "brand_formatted": {
            "294925": "$984.70"
        },
        "licensee_formatted": {
            "294927": "$984.70"
        }
    },
    "shipping": "$0.00",
    "shipping_raw": 0,
    "tax": "$93.55",
    "tax_raw": 93.55,
    "grand_total": "$1,078.25",
    "grand_total_raw": 1078.25
}
```