### Create Shopping Cart

####Headers
`Content-Type: application/json`

####Method
`POST`

####Request (Secure)
`curl https://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=create`

####Cookies
`mwrc_session_code_1_1` - Optional - If a session code is not passed, then one will be created for you and returned in the response. This session code must be persisted in order to maintain the session.

####Post Attributes
Name|Type|Description|Required
---|---|---|---
email|`Object`|[email object](/mwrc/mwrc-checkout-api/wiki/Email-Object)|Yes
phone|`Object`|[phone object](/mwrc/mwrc-checkout-api/wiki/Phone-Number-Object)|Yes
shipping|`Object`|[address object](/mwrc/mwrc-checkout-api/wiki/Address-Object)|Yes
items|`Array`|An array of [item objects](/mwrc/mwrc-checkout-api/wiki/Item-Object)|Yes

####Request Body Example
```javascript
{
    "email": {
        "email": "johndo2@test.com",
        "optin": 1
    },
    "phone": {
        "country_code": "1",
        "area_code": "555",
        "number": "5551234"
        "extension": "123",
        "description": "Mobile",
        "optin": 1
    },
    "shipping": {
        "first_name": "Dan",
        "last_name": "Schultz",
        "company_name": "",
        "address1": "101 Test Ave",
        "address2": "#D",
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
            "force_add": false
        },
        {
            "product_id": 62717,
            "exact_product_id": 355665,
            "full_sku": "",
            "quantity": 2,
            "force_add": false
        },
        {...}
    ]
}
```

#### Response Headers
````
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

#### Response

The result will be a JSON object containing all the current information about the order that was created.

Name|Type|Description
---|---|---
success|number|status value indicating status of the request 1 or 0
session_order_id|number|The is the MWRC order id that was created for this shopping cart. This should not be displayed to the customer until the order is completed.
session_code|string|MWRC session code created to maintain persistence, if one didn't exist in the originating request. This code should be stored locally and sent with future API requests to maintain session persistence. 
secure_session_code|string|MWRC secure session code created, is required to submit the subsequent secure API requests. Must store and persist for future requests.
order_details|object|[Order-Details object](/mwrc/mwrc-checkout-api/wiki/Order-Details-Object) 
shipping_options|array|An array of [Shipping-Option objects] (/mwrc/mwrc-checkout-api/wiki/Shipping-Option-Object)
customer_info|object|[Customer-Info object] (/mwrc/mwrc-checkout-api/wiki/Customer-Info-Object)

#### Response JSON Body
```javascript
{
    "success": 1,
    "session_order_id": 2895961,
    "session_code": "CrFtWXbqycvejshAVHd0",
    "secure_session_code": "v15Zn6H33iNNcWPKVvER",
    "order_details": {
        "licensee_ship_from": {
            "294927": "Buffalo, NY"
        },
        "licensee_ship_amount": {
            "294927": {
                "max_ship_credit": 0,
                "shipping_raw": 0,
                "shipping_formatted": "$0.00"
            }
        },
        "order_prompt_groups": null,
        "items": {
            "3550292": {
                "name": "Micro Vario Carbon",
                "permalink": "micro-vario-carbon",
                "product_id": "62712",
                "order_detail_id": "3550292",
                "exact_product_id": "355653",
                "quantity": "1",
                "brand_entity_id": "294925",
                "licensee_entity_id": "294927",
                "retailer_entity_id": "317749",
                "gift_card": "no",
                "product_prompt_groups": null,
                "product_name_link": "<a href=\"http://rei1071.devel2.mwrc.net/en/product.php?product_id=62712&show_menu=yes\">Micro Vario Carbon</a>",
                "unit_price": 199.95,
                "unit_price_formatted": "$199.95",
                "quantity_price": 199.95,
                "quantity_price_formatted": "$199.95",
                "part_number": "T6322274",
                "retailer": "REI #107",
                "configs": [],
                "extra_summary": "",
                "extra_cart": "",
                "image": "/images/dyn/sitemin_file.php?table=product_images&primary=product_image_id&value=208831&field=image&filename=T6322274_thumb1.jpg",
                "full_sku": "T6322274"
            },
            "000000": {...},
            "000000": {...}
        },
        "totals": {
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
        },
        "related_products": [],
        "ship_to_retailer_address": {
            "record": null,
            "formatted": ""
        },
        "available_ship_to_countries": {
            "1": {
                "abbrev": "US",
                "name": "United States"
            }
        },
        "ship_to_address_cust": {
            "country_id": "1",
            "country_abbrev": "US",
            "country_rec": {
                "country_id": "1",
                "continent_id": "4",
                "name": "United States",
                "abbrev": "US",
                "abbrev3": "USA",
                "phone_code": "1",
                "uses_postal_code": "yes",
                "is_eu": "no"
            },
            "state_id": "5",
            "state_abbrev": "CA",
            "state_other": "CA",
            "city": "Culver City",
            "postal_code": "90230",
            "residential_address": 1,
            "signature_required": 0
        },
        "item_quantity": 6,
        "item_quantity_by_licensee": {
            "294927": 5
        },
        "remaining_orderable_qty": {
            "51189": "101",
            "62712": "996",
            "62717": "998"
        }
    },
    "shipping_options": [
        {
            "shipping_method_group_id": 21,
            "shipping_method_id": 7,
            "raw_value": 0,
            "shipping_method_group_name": "Economy/Ground",
            "shipping_amount": "$0.00",
            "misc_notes": ""
        },
        {
            "shipping_method_group_id": 3,
            "shipping_method_id": 6,
            "raw_value": 22243,
            "shipping_method_group_name": "Three-day",
            "shipping_amount": "$222.43",
            "misc_notes": ""
        },
        {
            "shipping_method_group_id": 2,
            "shipping_method_id": 5,
            "raw_value": 28443,
            "shipping_method_group_name": "Two-day",
            "shipping_amount": "$284.43",
            "misc_notes": ""
        },
        {
            "shipping_method_group_id": 1,
            "shipping_method_id": 2,
            "raw_value": 55354,
            "shipping_method_group_name": "Next-day",
            "shipping_amount": "$553.54",
            "misc_notes": ""
        }
    ],
    "customer_info": {
        "email": {
            "email": "dan@formula23.com"
        },
        "phone": {
            "country_code": "1",
            "area_code": "310",
            "number": "6004938"
        },
        "shipping_address": {
            "first_name": "John",
            "last_name": "Doe",
            "company_name": "My Company",
            "address1": "101 Test Ave",
            "address2": "#B",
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
}
```