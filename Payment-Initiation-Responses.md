## Responses

| Code  | Key | Description |
| ----- |-------------|-------------|
| 200   | Ok          | PUT, GET Response Codes |
| 201   | Created     | POST response code where Payment Initiation or Consent Request was correctly performed. | 
| 202   | Accepted    | DELETE response code, where a payment resource can be cancelled in general, but where a cancellation authorisation is needed in addition. | 	
| 204   | No Content  | DELETE response code where a consent resource was successfully deleted. The code indicates that the request was performed, but no content was returned |
| 400 | BAD_REQUEST_400_PIS |  |
| 401 | UNAUTHORIZED_401_PIS | |
| 403 | FORBIDDEN_403_PIS | |
| 404 | NOT_FOUND_404_PIS | |
| 405 | METHOD_NOT_ALLOWED_405_PIS | |
| 406 | NOT_ACCEPTABLE_406_PIS | |
| 408 | REQUEST_TIMEOUT_408_PIS | |
| 409 | CONFLICT_409_PIS | |
| 415 | UNSUPPORTED_MEDIA_TYPE_415_PIS | |
| 429 | TOO_MANY_REQUESTS_429_PIS | |
| 500 | INTERNAL_SERVER_ERROR_500_PIS | |
| 503 | SERVICE_UNAVAILABLE_503_PIS | |
