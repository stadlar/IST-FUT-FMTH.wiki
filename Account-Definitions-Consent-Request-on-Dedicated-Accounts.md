# Consent Request on Dedicated Accounts

## Request

### Path Parameters
...

### Request Header
| Attribute                             | Type     | Condition    | Description                                                                                                                                                                                                                                                                                                |
|---------------------------------------|----------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID                          | UUID     | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                                                                                                              |
| PSU-ID                                | String   | Conditional  | Client ID of the PSU in the ASPSP client interface. Might be mandated in the ASPSP’s documentation. It might be contained even if an OAuth2 based authentication was performed in a pre-step In this case the ASPSP might check whether PSU-ID and token match, according to ASPSP documentation."         |
| PSU-ID-Type                           | String   | Conditional  | Type of the PSU-ID, needed in scenarios where PSUs have several PSU-IDs as access possibility.                                                                                                                                                                                                             |
| PSU-Corporate-ID                      | String   | Conditional  | Might be mandated in the ASPSP's documentation. Only used in a corporate context.                                                                                                                                                                                                                          |
| PSU-Corporate-ID-Type                 | String   | Conditional  | Might be mandated in the ASPSPs documentation. Only used in a corporate context.                                                                                                                                                                                                                           |
| Authorization                         | String   | Conditional  | If OAuth2 has been chosen as pre-step to authenticate the PSU.                                                                                                                                                                                                                                             |
| TPP-Redirect-Preferred                | Boolean  | Optional     | If it equals "true", the TPP prefers a redirect.                                                                                                                                                                                                                                                           |
| TPP-Redirect-URI                      | String   | Conditional  | URI of the TPP, where the transaction flow shall be redirected to after a Redirect. Mandated for the Redirect SCA Approach (including OAuth2 SCA approach), specifically when TPP-Redirect-Preferred equals "true". See Section 4.8 for further requirements on this header. Always use this header field. |
| TPP-Nok-Redirect-URI                  | String   | Optional     |                                                                                                                                                                                                                                                                                                            |
| TPP-Explicit-Authorisation-Preferred  | Boolean  | Optional     | If it equals "true", the TPP prefers to start the authorisation process separately, e.g. because of the usage of a signing basket. This preference might be ignored by the ASPSP, if a signing basket is not supported as functionality.                                                                   |
| TPP-Notification-URI                  | String   | Optional     | URI for the Endpoint of the TPP-API to which the status of the consent should be sent.                                                                                                                                                                                                                     |
| TPP-Notification-Content-Preferred    | String   | Optional     | The string has the form. status=X1, …, Xn where Xi is one of the constants SCA.                                                                                                                                                                                                                            |

### Request Body

| Attribute                  | Type            | Condition  | Description                                                                                                                                              |
|----------------------------|-----------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| access                     | Account Access  | Mandatory  | Requested access services.                                                                                                                               |
| recurringIndicator         | Boolean         | Mandatory  | true, if the consent is for recurring access to the account data. false, if the consent is for one access to the account data                            |
| validUntil                 | ISODate         | Mandatory  | This parameter is requesting a valid until date for the requested consent. The content is the local ASPSP date in ISODate Format, e.g. 2017-10-30.       |
| frequencyPerDay            | Integer         | Mandatory  | This field indicates the requested maximum frequency for an access without PSU involvement per day. For a one-off access, this attribute is set to "1".  |
| combinedService Indicator  | Boolean         | Mandatory  | If true indicates that a payment initiation service will be addressed in the same "session".                                                             |


## Response

### Response Header

| Attribute                   | Type     | Condition    | Description                                                                                                                        |
|-----------------------------|----------|--------------|------------------------------------------------------------------------------------------------------------------------------------|
| Location                    | String   | Mandatory    | Location of the created resource.                                                                                                  |
| X-Request-ID                | UUID     | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                      |
| ASPSP-SCA-Approach          | String   | Conditional  | Possible values are: REDIRECT                                                                                                      |
| ASPSP-Notification-Support  | Boolean  | Conditional  | true if the ASPSP supports resource status notification services.                                                                  |
|                             |          |              | false if the ASPSP supports resource status notification in general, but not for the current request.                              |
| ASPSP-Notification-Content  | String   | Conditional  | The string has the form status=X1, …, Xn where Xi is one of the constants SCA, PROCESS, LAST and where constants are not repeated. |

### Response Body

| Attribute         | Type                             | Condition    | Description                                                                                                                                                                                                                                                                                                                  |
|-------------------|----------------------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| consentStatus     | Consent Status                   | Mandatory    | authentication status of the consent                                                                                                                                                                                                                                                                                         |
| consentId         | String                           | Mandatory    | Identification of the consent resource as it is used in the API structure                                                                                                                                                                                                                                                    |
| scaMethods        | Array of Authentication Objects  | Conditional  | This data element might be contained, if SCA is required and if the PSU has a choice between different authentication methods. Depending on the risk management of the ASPSP this choice might be offered before or after the PSU has been identified with the first relevant factor, or if an access token is transported.  |
| chosenSca Method  | Authentication Object            | Conditional  | This data element is only contained in the response if the ASPSP has chosen the Embedded SCA Approach, if the PSU is already identified with the first relevant factor or alternatively an access token, if SCA is required and if the authentication method is implicitly selected.                                         |
| challengeData     | Challenge                        | Conditional  | It is contained in addition to the data element chosenScaMethod if challenge data is needed for SCA. In rare cases this attribute is also used in the context of the startAuthorisationWithPsuAuthentication or startAuthorisationWithEncryptedPsuAuthentication link.                                                       |
| _links            | Links                            | Mandatory    | A list of hyperlinks to be recognised by the TPP.                                                                                                                                                                                                                                                                            |
|                   |                                  |              | Type of links admitted in this response (which might be extended by single ASPSPs as                                                                                                                                                                                                                                         |
| psuMessage        | Max512Text                       | Optional     | Text to be displayed to the PSU, e.g. in a Decoupled SCA Approach                                                                                                                                                                                                                                                            |

### Response Code

HTTP Response Code equals 201.

#### Example
```
POST /v1/consents

*Request*
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7756
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:37 GMT
{
  "access": {
  "balances": [
    { "iban": "DE40100100103307118608" },
    { "iban": "DE02100100109307118603", "currency": "USD"},
    { "iban": "DE67100100101306118605" }
  ],
  "transactions": [
    { "iban": "DE40100100103307118608" },
    { "maskedPan": "123456xxxxxx1234" }
  ]
},
"recurringIndicator": true,
"validUntil": "2017-11-01",
"frequencyPerDay": "4"
}

*Response*
HTTP/1.x 201 Created
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
ASPSP-SCA-Approach: REDIRECT
Date: Sun, 06 Aug 2017 15:05:47 GMT
Location: "v1/consents/1234-wertiq-983"
Content-Type: application/json
{
  "consentStatus": "received",
  "consentId": "1234-wertiq-983",
  "_links": {
    "scaRedirect": {"href": "https://www.testbank.com/authentication/1234-wertiq-983"},
    "status": {"href": "/v1/consents/1234-wertiq-983/status"},
    "scaStatus": {"href": "v1/consents/1234-wertiq-983/ authorisations/123auth567"}
  }
}
```
