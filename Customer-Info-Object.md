#Customer Info Object

####Description
Object containing customer information.

####Attributes
Name|Type|Description
---|---|---
email|object|Email object
phone|object|Phone object
shipping|object|Address object

#### Example Object

```
{
    "email": {
        "email": "johndoe@test.com",
        "optin": 1
    },
    "phone": {
        "country_code": "1",
        "area_code": "310",
        "number": "5551234"
    },
    "shipping_address": {
        "first_name": "John",
        "last_name": "Doe",
        "company_name": "Test Company",
        "address1": "101 Test Ave",
        "address2": "#807",
        "city": "Culver City",
        "state": "California",
        "state_id": "5",
        "postal_code": "90230",
        "country_id": "1",
        "residential_address": 0,
        "country": "United States",
        "country_abbrev": "US",
        "country_abbrev3": "USA",
        "state_abbrev": "CA"
    }
}
```