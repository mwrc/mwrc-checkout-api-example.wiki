#### Response Headers
````
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8
```

#### Response

The result will be a JSON object containing error details about the originating request

Name|Type|Description
---|---|---
success|integer|status value indicating status of the request 1 or 0
message|object|An object with a key of `errors` and value is an array of [Error objects](/mwrc/mwrc-checkout-api-example/wiki/Error-Object) 
meta|object|[Meta object] (/mwrc/mwrc-checkout-api/wiki/Meta-Object)


#### Response JSON Body
```javascript
{
    "success": 0,
    "message": {
        "errors": [
            {
                "field": "",
                "error_msg": ""
            },
            {...}
        ]
    },
    "meta": {
        "session_order_id": "2921300",
        "session_code": "jK5ZU2LUBsUKpOvese42",
        "secure_session_code": "BOVnEJK7RZ6FqAQS3Cz4"
    }
}
```