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

| Attribute     | Type  | Condition  |
|---------------|-------|------------|
| X-Request-ID  | UUID  | Mandatory  |

### Response Body

| Attribute      | Type            | Condition  | Description                                          |
|----------------|-----------------|------------|------------------------------------------------------|
| consentStatus  | Consent Status  | Mandatory  | This is the overall lifecycle status of the consent. |

### Response Code

HTTP Response Code equals 200.

#### Example
```
GET /v1/consents/{consentId}/status

*Request*
GET https://api.testbank.com/v1/consents/qwer3456tzui7890/status
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:46 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "consentStatus": "valid"
}
```
