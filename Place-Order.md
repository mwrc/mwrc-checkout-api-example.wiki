##Place order

####Headers
`Content-Type: application/json`

####Method
`POST`

####Request
`curl https://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=checkout`

####Cookies
`mwrc_session_code_1_1` - Required (Value returned from initial `create cart` [API Request](/mwrc/mwrc-checkout-api-example/wiki/Create-Shopping-Cart))

`mwrc_secure_session_code` - Required (Value returned from initial `create cart` [API Request](/mwrc/mwrc-checkout-api-example/wiki/Create-Shopping-Cart))

####Post Attributes
Name|Type|Description|Required
---|---|---|---
billing_shipping_name|`string`|Is the billing address the same as shipping address - Options: `Yes`/`No`|Yes|
billing|`object`|[address object](/mwrc/mwrc-checkout-api/wiki/Address-Object)|No
card|`object`|[card object](/mwrc/mwrc-checkout-api/wiki/Card-Object)|Yes

####Request Body Example
TBD

#### Response Headers
````
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

#### Response
TBD

#### Response JSON Body
TBD
