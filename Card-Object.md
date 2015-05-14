#Card Object

####Description
Encrypted Credit Card string used to complete the order

####Attributes
Name|Type|Description|Required
---|---|---|---
card_encrypt|string|PGP encrypted credit card Information - Review [MWRCEncrypt Library](https://github.com/mwrc/mwrc-checkout-api-example/wiki/MWRCEncrypt-Integration) documentation on how to generate this encrypted data|Yes

#### Example Object

```
{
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
```