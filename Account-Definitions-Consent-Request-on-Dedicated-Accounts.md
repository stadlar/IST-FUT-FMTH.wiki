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

## Response

### Response Header

### Response Body

### Response Code

#### Example
```

```
