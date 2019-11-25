# Get Status Request

## Request

### Path Parameters
| Attribute  | Type    | Description                                                  |
|------------|---------|--------------------------------------------------------------|
| consentId  | String  | The consent identification assigned to the created resource. |

### Request Header

| Attribute                                             | Type    | Condition    | Description                                                                                                                                                                                                                                                                        |
|-------------------------------------------------------|---------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID                                          | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                                                                                      |
| Authorization                                         | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the current PIS transaction or in a preceding AIS service in the same session, if no such OAuth2 SCA approach was chosen in the current PIS transaction.  |

### Request Body

.

## Response

### Response Header

.

### Response Body

.

### Response Code

HTTP Response Code equals 200.

#### Example
```
POST /v1/consents

*Request*
 

*Response*

```
