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
        "card_encrypt": "-----BEGIN PGP MESSAGE-----\r\nVersion: haneWIN JavascriptPG v2.0\r\n\r\nhMwDOptkmXhWRB8BBf92dH6xbs114scy8rUUL3M8Mt6ZBfaR71eRB9S0wjZS\r\ns3CnCX6pVY2uwae+Xv65UD1B4kajC78sVA2eVPOvvQCe3fByB4XmjVwNhAwe\r\nU4duV/Fkh9lZp7I2IIqsK1lgcVZlPDfHLnGhsXytNIj0l9T89Hk+SCinTe8g\r\nDc/GcxkcddDal/LMsE2PJMYh7vFY69Jkt5VprgckrUnUmhmNwNy1A3nMfh/L\r\nGluzWWx67Ir62Io96vM9PcMWmnD5TThuPeSkOQ0XneyFWnpb1JgHBgRN5dCX\r\nwVDJQ4W/Qkja9+Wgqf6hcmn+iR18kXJfvt5qpqSgdH2IzwG2Irphrg==\r\n=ig7W\r\n-----END PGP MESSAGE-----\r\n|202"
    }
}
```

#### Response Headers
````
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

#### Response
TBD

#### Response JSON Body
TBD
