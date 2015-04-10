#Card Object

####Description
Credit Card used to complete the order

####Attributes
Name|Type|Description|Required
---|---|---|---
number|string|Encrypted Credit Card Number|Yes
cvv|string|Encrypted Credit Card CVV|Yes
exp_mm|string|Credit Card Expiration month. Format: MM|Yes
exp_yyyy|string|Credit Card Expiration year. Format: YYYY|Yes

#### Example Object

```
{
    "number": "4111111111111111",
    "code": "123",
    "exp_mm": "01",
    "exp_yyyy": "2017"
}
```