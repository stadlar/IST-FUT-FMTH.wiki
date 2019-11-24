# Payment Definitions Payment Cancellation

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
| Accept                                                | String  | Optional     | The TPP can indicate the formats of status reports supported together with prioritization following the HTTP header definition.                                                                                                                                            The formats supported by this specification is JSON |

## Response

### Response Header


| Attribute     | Type  | Condition  | Description                                                                   |
|---------------|-------|------------|-------------------------------------------------------------------------------|
| X-Request-ID  | UUID  | Mandatory  | ID of the request, unique to the call, as determined by the initiating party. |


### Response Body

| Attribute          | Type                | Condition    | Description                                                                                                                                              |
|--------------------|---------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| transactionStatus  | Transaction Status  | Mandatory    | In case where the Payment Initiation Request was JSON encoded as defined in Section 5.3.1, the status is returned in this JSON based encoding. [transactionStatus defined](https://github.com/stadlar/IST-FUT-FMTH/wiki/Data-Model#describe-attributes)           |
| fundsAvailable     | Boolean             | Conditional  | This data element is contained, if supported by the ASPSP, if a funds check has been performed and if the transactionStatus is "ATCT", "ACWC" or "ACCP". |

### Response Code
The HTTP response code equals 200.

#### Example
```
*Request*
GET /v1/{payment-service}/{payment-product}/{paymentId}/status
Accept: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:07 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:08 GMT
Content-Type: application/json
{
"transactionStatus": "ACCP",
"fundsAvailable": true
}
```
