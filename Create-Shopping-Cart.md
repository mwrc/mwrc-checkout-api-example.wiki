### Create Shopping Cart

####Headers
`Content-Type: application/json`

####Method
`POST`

####Request
`curl http://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=create`

####Post Attributes
Name|Type|Description|Required
---|---|---|---
email|`Object`|[email object](/mwrc/mwrc-checkout-api/wiki/Email-Object)|Yes
phone|`Object`|[phone object](/mwrc/mwrc-checkout-api/wiki/Phone-Number-Object)|Yes
shipping|`Object`|[address object](/mwrc/mwrc-checkout-api/wiki/Address-Object)|Yes
items|`Array`|An array of [item objects](/mwrc/mwrc-checkout-api/wiki/Item-Object)|Yes

####Post Data Example - JSON Format
```javascript
{
    "email": {
        "email": "dan@formula23.com"
    },
    "phone": {
        "country_code": "1",
        "area_code": "310",
        "number": "6004938"
    },
    "shipping": {
        "first_name": "Dan",
        "last_name": "Schultz",
        "company_name": "F23, Inc.",
        "address1": "101 Test Ave",
        "address2": "#807",
        "city": "Culver City",
        "state": "CA",
        "postal_code": "90230",
        "country": "US"
    },
    "items": [
        {
            "product_id": 0,
            "exact_product_id": 0,
            "full_sku": "T6322274",
            "quantity": 1,
            "unit_price": 139.95,
            "unit_price_discount": 0,
            "price": 139.95,
            "force_add": false
        },
        {
            "product_id": 62717,
            "exact_product_id": 355665,
            "full_sku": "",
            "quantity": 2,
            "unit_price": 169.95,
            "unit_price_discount": 99,
            "price": 198,
            "force_add": false
        },
        {...}
    ]
}
```

####Response Headers

####Response Body
