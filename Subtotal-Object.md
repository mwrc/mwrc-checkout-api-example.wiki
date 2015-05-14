#Subtotal Object

####Description
The object contains order subtotal amounts broken down by brand and licensee.

####Attributes
Name|Type|Description
---|---|---|---
0|object|An object that contains the grand total order amount for all brand/licensees on the order
brand|object|An object with a key of the brand id and value is the subtotal amount for the given brand unformatted
licensee|object|An object with a key of the licensee id and value is the subtotal amount for the given licensee unformatted
brand_formatted|object|An object with a key of the brand id and value is the subtotal amount for the given brand formatted
licensee_formatted|object|An object with a key of the licensee id and value is the subtotal amount for the given licensee formatted

#### Example Object
```
{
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
}
```