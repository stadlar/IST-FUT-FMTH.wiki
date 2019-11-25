## Responses

| Code  | Key | Description |
| ----- |-------------|-------------|
| 200   | Ok          | PUT, GET Response Codes |
| 201   | Created     | POST response code where Payment Initiation or Consent Request was correctly performed. | 
| 202   | Accepted    | DELETE response code, where a payment resource can be cancelled in general, but where a cancellation authorisation is needed in addition. | 	
| 204   | No Content  | DELETE response code where a consent resource was successfully deleted. The code indicates that the request was performed, but no content was returned |
| 400 | Bad Request | Validation error occurred. This code will cover malformed syntax in request or incorrect data in payload. |
| 401 | Unauthorized | The TPP or the PSU is not correctly authorized to perform the request. Retry the request with correct authentication information. |
| 403 | Forbidden | Returned if the resource that was referenced in the path exists but cannot be accessed by the TPP or the PSU. This code should only be used for non-sensitive id references as it will reveal that the resource exists even though it cannot be accessed. |
| 404 | Not found | Returned if the resource or endpoint that was referenced in the path does not exist or cannot be referenced by the TPP or the PSU. |
| 405 | Method Not Allowed | This code is only sent when the HTTP method (PUT, POST, DELETE, GET etc.) is not supported on a specific endpoint. It has nothing to do with the consent, payment or account information data model. |
| 406 | Not Acceptable | The ASPSP cannot generate the content that the TPP specified in the Accept header. |
| 408 | Request Timeout | The server is still working correctly, but an individual request has timed out. |
| 409 | Conflict | The request could not be completed due to a conflict with the current state of the target resource. |
| 415 | Unsupported Media Type | The TPP has supplied a media type which the ASPSP does not support. |
| 429 | Too Many Requests | The TPP has exceeded the number of requests allowed by the consent or by the RTS. |
| 500 | Internal Server Error | Internal server error occurred. |
| 503 | Service Unavailable | The ASPSP server is currently unavailable. Generally, this is a temporary state. |
