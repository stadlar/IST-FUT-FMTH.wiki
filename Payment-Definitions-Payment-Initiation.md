# Payment Initiation Request

## Request

### Path Parameters
| Attribute        | Type   | Description                                                                                                            |
|------------------|--------|------------------------------------------------------------------------------------------------------------------------|
| payment- service | String | The possible values are “payments”, “bulk-payments” and “periodic-payments”.  See [[Payment-Product\|Payment-Service]] |
| payment- product | String | The addressed payment product endpoint, e.g. for SEPA Credit Transfers (SCT). See [[Payment-Product\|Payment-Product]] |

### Request Header
All methods in the payment service have the same request header [[Payment Request Header|Payment-Request-Header]].

## Response

### Response Header
All methods in the payment service have the same response header [[Payment Response Header|Payment-Response-Header]].

### Response Body
All methods in the payment service have the same response body [[Payment Response Body|Payment-Response-Body]]

# Single Payment
- Icelandic Domestic Credit Transfer
  - Account -> Account
- Domestic Claim Payment
  - Account -> Claim
- Domestic Card Topup
  - Account -> Credit card

| Data Element                               | Type                   | Icelandic Domestic Credit Transfer  | SCT INST EU Core  | Target2 Paym. Core  | Cross Border CT Core  |
|--------------------------------------------|------------------------|--------------|-------------------|---------------------|-----------------------|
| endToEnd Identification                    | Max35Text              | optional     | optional          | optional            | n.a.                  |
| debtorAccount (incl. type)                 | Account Reference      | mandatory    | mandatory         | mandatory           | mandatory             |
| debtorId                                   | Max35Text              | n.a.         | n.a.              | n.a.                | n.a.                  |
| ultimateDebtor                             | Max70Text              | n.a.         | n.a.              | n.a.                | n.a.                  |
| instructedAmount (inc. Curr.)              | Amount                 | mandatory    | mandatory         | mandatory           | mandatory             |
| currencyOfTransfer9                        | Currency Code          | n.a.         | n.a.              | n.a.                | n.a.                  |
| exchangeRateInformation                    | Payment Exchange Rate  | n.a.         | n.a.              | n.a.                | n.a.                  |
| creditorAccount                            | Account Reference      | mandatory    | mandatory         | mandatory           | mandatory             |
| creditorAgent                              | BICFI                  | optional     | optional          | optional            | conditional10         |
| creditorAgentName                          | Max140Text             | n.a.         | n.a.              | n.a.                | n.a.                  |
| creditorName                               | Max70Text              | mandatory    | mandatory         | mandatory           | mandatory             |
| creditorId                                 | Max35Text              | n.a.         | n.a.              | n.a.                | n.a.                  |
| creditorAddress                            | Address                | optional     | optional          | optional            | conditional11         |
| creditorNameAnd Address                    | Max140Text             | n.a.         | n.a.              | n.a.                | n.a.                  |
| ultimateCreditor                           | Max70Text              | n.a.         | n.a.              | n.a.                | n.a.                  |
| purposeCode                                | Purpose Code           | n.a.         | n.a.              | n.a.                | n.a.                  |
| chargeBearer                               | Charge Bearer          | n.a.         | n.a.              | optional            | conditional12         |
| serviceLevel                               | Service Level Code     | n.a.         | n.a.              | n.a.                | n.a.                  |
| remittance Information Unstructured        | Max140Text             | optional     | optional          | optional            | optional              |
| remittance Information Unstructured Array  | Array of Max140Text    | n.a.         | n.a.              | n.a.                | n.a.                  |
| remittance Information Structured          | Remittance             | n.a.         | n.a.              | n.a.                | n.a.                  |
| requestedExecution Date                    | ISODate                | n.a.         | n.a.              | n.a.                | n.a.                  |
| requestedExecution Time                    | ISODateTime            | n.a.         | n.a.              | n.a.                | n.a.                  |

### Response Code
The HTTP response code equals 201.

#### Example
```
Url: /v1/{payment-service}/{payment-product}

*Request*
POST https://api.testbank.com/v1/payments/sepa-credit-transfers
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
PSU-IP-Address: 192.168.8.78
PSU-GEO-Location: GEO:52.506931,13.144558
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:02:37 GMT
{
    "instructedAmount": {"currency": "EUR", "amount": "123.50"},
    "debtorAccount": {"iban": "DE40100100103307118608"},
    "creditorName": "Merchant123",
    "creditorAccount": {"iban": "DE02100100109307118603"},
    "remittanceInformationUnstructured": "Ref Number Merchant"
}

*Response (OAuth2 SCA approach)*
HTTP/1.x 201 Created
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
ASPSP-SCA-Approach: REDIRECT
Date: Sun, 06 Aug 2017 15:02:42 GMT
Location: https://www.testbank.com/psd2/v1/payments/sepa-credit-transfers/1234-wertiq-983
Content-Type: application/json
{
"transactionStatus": "RCVD",
"paymentId": "1234-wertiq-983",
"_links": {
    "scaOAuth": {
        "href": "https://www.testbank.com/oauth/.well-known/oauth-authorization-server"},
    "self": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983"},
    "status": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983/status"},
    "scaStatus": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983/authorisations/123auth456"}
    }
}
```


# Future Dated Payments
Use same Single Payment message with date in "requestedExecutionDate" field

# Batch Payments
| Data Element                | Type               | Condition  | Description                                                                                                                                                                                                                                                                           |
|-----------------------------|--------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| batchBookingPreferred       | Boolean            | optional   | If this element equals true, the PSU prefers only one booking entry. If this element equals false, the PSU prefers individual booking of all contained individual transactions. The ASPSP will follow this preference according to contracts agreed on with the PSU.                  |
| debtorAccount (incl. type)  | Account Reference  | mandatory  |                                                                                                                                                                                                                                                                                       |
| paymentInformationId        | Max35Text          | n.a.       | Unique identification as assigned by the sending party to unambiguously identify this bulk payment. - This attribute may be used by ASPSPs or communities as an optional field. - Remark for Future: This attribute might be made mandatory in the next version of the specification. |
| requestedExecutionDate      | ISODate            | optional   | If contained, the payments contained in this bulk will be executed at the addressed date. This field may not be used together with the field requestedExecutionTime.                                                                                                                  |
| requestedExecutionTime      | ISODateTime        | optional   | If contained, the payments contained in this bulk will be executed at the addressed Date/Time. This field may not be used together with the field requestedExecutionDate.                                                                                                             |
| payments                    | Bulk Entry         | mandatory  | The Bulk Entry Type is a type which follows the JSON formats for the supported products for single payments, excluding the data elements: debetorAccount, requestedExecutionDate, requestedExecutionTime. Those three data elements may not be contained in any bulk entry.           |
