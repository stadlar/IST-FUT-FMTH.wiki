# Payment Definitions Get Payment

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

### Response Code
The HTTP response code equals 200.

#### Example - Single Payment
```
*Request*
GET /v1/{payment-service}/{payment-product}/{paymentId}
Accept: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:07 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:08 GMT
Content-Type: application/json
{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"iban": "IS02100100109307118603"},
    "purposeCode": "Transfer",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ]
}
```

#### Example - Bulk Payments
```
*Request*
GET /v1/{payment-service}/{payment-product}/{paymentId}
Accept: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:07 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:08 GMT
Content-Type: application/json
{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "debtorAccount": {"iban": "IS40100100103307118608"},
        "creditorAccount": {"iban": "IS02100100109307118603"},
        "purposeCode": "Transfer",
        "ultimateDebtor": "0101714569",                                     
        "remittanceInformationStructured": { 
          "referenceissuer": "RF67123456780",                               
          "reference": "RF67123456780" }                                     
        "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
        "remittanceInformationUnStructuredArray": [                         
          { "Fyrir greiðanda" }                                             
        ]
      }
    ]
}
```

#### Example - Periodic Payments
```
*Request*
GET /v1/{payment-service}/{payment-product}/{paymentId}
Accept: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:07 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:04:08 GMT
Content-Type: application/json
{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"iban": "IS02100100109307118603"},
    "purposeCode": "Transfer",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ],
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```
