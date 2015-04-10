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
    "first_name": "John",
    "last_name": "Doe",
    "company_name": "My Company",
    "address1": "101 Test Ave",
    "address2": "Suite 1",
    "city": "Los Angeles",
    "state": "CA",
    "postal_code": "90230",
    "country": "US"
}
```