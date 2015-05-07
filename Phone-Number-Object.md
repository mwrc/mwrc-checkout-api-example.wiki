#Phone Number Object

####Description
Customer's phone number

####Attributes
Name|Type|Description|Default|Required
---|---|---|---|---
country_code|string|The phone numbers country code||Yes
area_code|string|The phone numbers area code||Yes
number|string|The base phone number||Yes
extension|string|The phone numbers extension||No
description|string|Type of number. Phone, Fax, Mobile, etc.||No
optin|string|Opt phone number in for communication via text messaging|`no`|No

#### Example Object

```
{
    "country_code": "1",
    "area_code": "310",
    "number": "6004938",
    "extension": "123",
    "description": "Mobile",
    "optin": "yes"
}
```