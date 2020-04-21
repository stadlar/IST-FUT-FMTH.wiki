# Payment Definitions Get Payment Id

**Call**<br>
GET /v1/{payment-service}/{payment-product}/info/{endToEndIdentification}<br>

The response of any payment initiation request includes the attribute 'paymentId' that is a unique number to identify the payment initiation request. The attribute 'paymentId' is then used to get information about the payment initiation request or cancel the request if the corresponding banks have not yet started processing the request. In the case of any communication problems when payment initiation request is sent and the response gets lost, the get payment id request can be used to lookup the 'paymentId' from the endToEndIdentification attribute. This is the reason why the endToEndIdentification attribute is required for any payment initiation request.

## Request

### Path Parameters
| Attribute        | Type   | Description                                                                                                            |
|------------------|--------|------------------------------------------------------------------------------------------------------------------------|
| payment- service | String | The possible values are “payments”, “bulk-payments” and “periodic-payments”.  See [[Payment-Service\|Payment-Service]] |
| payment- product | String | The addressed payment product endpoint, e.g. for SEPA Credit Transfers (SCT). See [[Payment-Product\|Payment-Product]] |
| endToEndIdentification | String | Identification of the related payment. |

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

### Response Code
The HTTP response code equals 200.

#### Example
```
*Request*
GET /v1/{payment-service}/{payment-product}/info/{endToEndIdentification}
Accept: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:07 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:08 GMT
Content-Type: application/json
{
    "paymentId": "278f475b-cfd2-4247-b330-cabfb10f2721",
}
```
