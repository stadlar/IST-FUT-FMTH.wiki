# Payment Definitions Transaction Status

## Request

### Path Parameters
| Attribute        | Type   | Description                                                                                                            |
|------------------|--------|------------------------------------------------------------------------------------------------------------------------|
| payment- service | String | The possible values are “payments”, “bulk-payments” and “periodic-payments”.  See [[Payment-Service\|Payment-Service]] |
| payment- product | String | The addressed payment product endpoint, e.g. for SEPA Credit Transfers (SCT). See [[Payment-Product\|Payment-Product]] |
| paymentId | String | Resource Identification of the related payment. |

### Request Header
| Attribute                                             | Type    | Condition    | Description                                                                                                                                                                                                                                                                        |
|-------------------------------------------------------|---------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID                                          | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                                                                                      |
| Authorization                                         | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the current PIS transaction or in a preceding AIS service in the same session if no such OAuth2 SCA approach was chosen in the current PIS transaction.  |
| Accept                                                | String  | Optional     | The TPP can indicate the formats of status reports supported together with prioritisation following the HTTP header definition.                                                                                                                                            The formats supported by this specification is JSON |

## Response

### Response Header


| Attribute     | Type  | Condition  | Description                                                                   |
|---------------|-------|------------|-------------------------------------------------------------------------------|
| X-Request-ID  | UUID  | Mandatory  | ID of the request, unique to the call, as determined by the initiating party. |
