# Delete an Account Information Consent Object

## Request

### Path Parameters

| Attribute  | Type    | Description                                                  |
|------------|---------|--------------------------------------------------------------|
| consentId  | String  | The consent identification assigned to the created resource. |

### Request Header

| Attribute                                             | Type    | Condition    | Description                                                                                                                                                                                                                                                                        |
|-------------------------------------------------------|---------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID                                          | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                                                                                      |
| Authorization                                         | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the current PIS transaction or in a preceding AIS service in the same session if no such OAuth2 SCA approach was chosen in the current PIS transaction.  |

### Request Body

No request body

## Response

### Response Header

| Attribute     | Type  | Condition  | Description                                                                   |
|---------------|-------|------------|-------------------------------------------------------------------------------|
| X-Request-ID  | UUID  | Mandatory  | ID of the request, unique to the call, as determined by the initiating party. |

### Response Body

.

### Response Code

.

#### Example
```
DELETE /v1/consents/{consentId}

*Request*
DELETE https://api.testbank.com/v1/consents/qwer3456tzui7890
X-Request-ID 99391c7e-ad88-49ec-a2ad-99ddcb1f7757
Date Sun, 13 Aug 2017 17:05:37 GMT 

*Response*
HTTP/1.x 204 No Content
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7757
Date: Sun, 06 Aug 2017 15:05:47 GMT
```