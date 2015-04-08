#Address Object

####Description
Customer's address. This address object can be used for both shipping and billing address objects.

####Attributes
Name|Type|Description|Required
---|---|---|---
first_name|string|Customers first name|Yes
last_name|string|The phone numbers area code|Yes
company_name|string|Shipping address company|No
address1|string|Street address|Yes
address2|string|Suite/Apt/Flr/Etc|No
city|string|Shipping city|Yes
state|string|Two letter state abbreviation for US|Yes
postal_code|string|Shipping address postal code|Yes
country|string|Two letter country abbreviation|Yes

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