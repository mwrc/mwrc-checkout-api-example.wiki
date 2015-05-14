#Meta Object

####Description
Object containing meta information.

####Attributes
Name|Type|Description
---|---|---
session_order_id|string|The is the MWRC order id that was created for this shopping cart. This should not be displayed to the customer until the order is completed.
session_code|string|MWRC session code created to maintain persistence, if one didn't exist in the originating request. This code should be stored locally and sent with future API requests to maintain session persistence. 
secure_session_code|string|MWRC secure session code created, is required to submit the subsequent secure API requests. Must store and persist for future requests. ** This is only returned if the request was over HTTPS ** 


#### Example Object

```
{
    "session_order_id": "2920640",
    "session_code": "qFYfzACDpY5cZ8juFSaD",
    "secure_session_code": "tueCPXzojAGsF2hDgnzW"
}
```