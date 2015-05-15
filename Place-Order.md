##Place order

####Headers
`Content-Type: application/json`

####Method
`POST`

####Request (Secure)
`curl https://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=checkout`

####Cookies
`mwrc_session_code_1_1` - Required (Value returned from initial `create cart` [API Request](/mwrc/mwrc-checkout-api-example/wiki/Create-Shopping-Cart))

`mwrc_secure_session_code` - Required (Value returned from initial `create cart` [API Request](/mwrc/mwrc-checkout-api-example/wiki/Create-Shopping-Cart))

####Post Attributes
Name|Type|Description|Required
---|---|---|---
billing_shipping_same|`string`|Is the billing address same as shipping address - Options: `Yes`/`No`|Yes
billing|`object`|[address object](/mwrc/mwrc-checkout-api/wiki/Address-Object)|No
card|`object`|[card object](/mwrc/mwrc-checkout-api/wiki/Card-Object)|Yes

####Request Body Example
```
{
    "billing_shipping_same": "no",
    "billing": {
        "first_name": "John",
        "last_name": "Doe",
        "company_name": "Test Company",
        "address1": "1234 Test Ave.",
        "address2": "",
        "city": "Culver City",
        "state": "CA",
        "postal_code": "90230",
        "country": "US"
    },
    "card": {
        "card_encrypt": "-----BEGIN PGP MESSAGE-----
Version: haneWIN JavascriptPG v2.0

hMwD5i1MiTJIZNwBBgCIrP7GDf8qT/bKNRlqI5vM+SAXi3PXAIwHQtSd3sQT
X7RDCl7LhU15M42uhlAm2RlkzOgWkagqN5C1qDPsziiWPqNqdkqZoxLiCcQZ
5Q57qJKs3h4mcfEB3VLAA1maCzX8ntElHlo1ZF/gcIKeqhufeArbjMnX4OIO
q55Rqf/e2iquGGcSaeID2CErefzxz/WAXlOB1wICe44j+d579nZ2H13JShiv
0HRRk0GgGih5RP8J70Sn1t7m1HC5zChBjC6kOfvks/O99Tt3W/rHjaylvuEf
9rkJEaiE+uz9tksCpQUQ2Fo4b0FUZCMPGaHtbWoK7ncpRwjRwUOQTQ==
=TPC7
-----END PGP MESSAGE-----|12"
    }
}
```

### Response

#### Response Headers - Success
````
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

#### Response Headers - Error
````
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8
```
[Error Response Details] (/mwrc/mwrc-checkout-api-example/wiki/Error-Response)

#### Response Body Description

The result will be a JSON object containing the new order id.

Name|Type|Description
---|---|---
success|integer|status value indicating status of the request 1 or 0
order_id|string|New order id for successful order.

#### Response JSON Body
```
{
    "success": 1,
    "order_id": "2915685"
}
```
