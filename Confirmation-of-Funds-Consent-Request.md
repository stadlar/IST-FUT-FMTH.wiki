# Confirmation of Funds Consent Request

## Request

### Path Parameters
...

### Request Header
| Attribute                 | Type                              | Condition    | Description |
|-----------------|-------------------|--------------|---------------------------------------|
| X-Request-ID | UUID | Mandatory | ID of the request, unique to the call, as determined by the initiating party. |
| PSU-ID | String | Conditional | Might be mandated in the ASPSP's documentation, if OAuth is not chosen as Pre-Step. |
| PSU-ID-Type | String | Conditional | Type of the PSU-ID, needed in scenarios where PSUs have several PSU-IDs as access possibility. |
| PSU-Corporate-ID | String | Conditional | Might be mandated in the ASPSP's documentation. Only used in a corporate context. |
| PSU-Corporate-ID-Type | String | Conditional | Might be mandated in the ASPSPs documentation. Only used in a corporate context. |
| Authorization | String | Conditional | If OAuth2 has been chosen as pre-step |
| TPP-Redirect-Preferred | Boolean | Optional | Should be True. If it equals "true", the TPP prefers a redirect over an embedded SCA approach. |
| TPP-Redirect-URI | String | Conditional | URI of the TPP, where the transaction flow shall be redirected to after a Redirect. |
| TPP-Nok-Redirect-URI | String | Optional | If this URI is contained, the TPP is asking to redirect the transaction flow to this address instead of the TPP-Redirect-URI in case of a negative result of the redirect SCA method. This might be ignored by the ASPSP. |
| TPP-Explicit-Authorisation-Preferred | Boolean | Optional | If it equals "true", the TPP prefers to start the authorisation process separately, e.g. because of the usage of a signing basket. This preference might be ignored by the ASPSP, if a signing basket is not supported as functionality. |

### Request Body
| Attribute                 | Type                              | Condition    | Description |
|-----------------|-------------------|--------------|---------------------------------------|
| account         | Account Reference | Mandatory    | Account, where the confirmation of funds service is aimed to be submitted to.|
| cardNumber      | Max35Text | Optional    | Card Number of the card issued by the PIISP. Should be delivered if available.|
| cardExpiryDate  | ISODate   | Optional    | Expiry date of the card issued by the PIISP.|
| cardInformation  | Max140Text  | Optional    | Additional explanation for the card product.|
| registrationInformation  | Max140Text  | Optional    | Additional information about the registration process for the PSU, e.g. a reference to the TPP / PSU contract.|

## Response

### Response Header
| Attribute                 | Type                              | Condition    | Description |
|-----------------|-------------------|--------------|---------------------------------------|
| Location        | String | Mandatory    | Location of the created resource |
| X-Request-ID    | UUID   | Mandatory    | ID of the request, unique to the call, as determined by the initiating party |
| ASPSP-SCA-Approach     |String | Conditional    | OAuth will be subsumed by the constant value REDIRECT |


### Response Body
| Attribute                 | Type                              | Condition    | Description |
|-----------------|-------------------|--------------|---------------------------------------|
| consentStatus | Consent Status | Mandatory    | authentication status of the consent |
| consentId | String | Mandatory    | Identification of the consent resource as it is used in the API structure |
| scaMethods | Array of Authentication Objects | Conditional | These methods shall be presented towards the PSU for selection by the TPP. |
| chosenScaMethod | Authentication Object | Conditional | Not required, except if banks supports Embedded SCA Approach |
| challengeData | Challenge | Conditional | Not required, except if banks supports Embedded SCA Approach |
| _links | Links | Mandatory | A list of hyperlinks to be recognised by the TPP. |
| psuMessage | Max512Text | Optional | Text to be displayed to the PSU, e.g. in a Decoupled SCA Approach |

### Response Code

HTTP Response Code equals 201.

#### Example
```
POST /v2/consents/confirmation-of-funds

*Request*

POST https://api.testbank.com/v2/consents/confirmation-of-funds
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7756
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:37 GMT
{
  "account": { "iban": "IS40100100103307118608" },
  "cardNumber": "1234567891234",
  "cardExpiryDate": "2020-12-31",
  "cardInformation": "MyMerchant Loyalty Card",
  "registrationInformation": "Your contract Number 1234 with MyMerchant is completed with the registration with your bank."
}

*Response*
HTTP/1.x 201 Created
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
ASPSP-SCA-Approach: REDIRECT
Date: Sun, 06 Aug 2017 15:05:47 GMT
Location: "v2/consents/confirmation-of-funds/1234-wertiq-983"
Content-Type: application/json
{
  "consentStatus": "received",
  "consentId": "1234-wertiq-983",
  "_links": {
    "scaRedirect": {"href": "https://www.testbank.com/authentication/1234-wertiq-983"},
    "status": {"href": "/v2/consents/confirmation-of-funds/1234-wertiq-983/status"},
    "scaStatus": {"href": "v2/consents/confirmation-of-funds/1234-wertiq-983/ authorisations/123auth567"}
  }
}

```