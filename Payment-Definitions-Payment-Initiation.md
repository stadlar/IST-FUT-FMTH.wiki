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
[[See Payment Product|Payment-Product]]

### Response Code
The HTTP response code equals 201.

# Future Dated Payments
Use same Single Payment message with date in "requestedExecutionDate" field

# Batch Payments
[[See Payment Product|Payment-Product]]

| Data Element                | Type               | Condition  | Description                                                                                                                                                                                                                                                                           |
|-----------------------------|--------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| batchBookingPreferred       | Boolean            | optional   | If this element equals true, the PSU prefers only one booking entry. If this element equals false, the PSU prefers individual booking of all contained individual transactions. The ASPSP will follow this preference according to contracts agreed on with the PSU.                  |
| debtorAccount (incl. type)  | Account Reference  | mandatory  |                                                                                                                                                                                                                                                                                       |
| paymentInformationId        | Max35Text          | N.A.       | Unique identification as assigned by the sending party to unambiguously identify this bulk payment. - This attribute may be used by ASPSPs or communities as an optional field. - Remark for Future: This attribute might be made mandatory in the next version of the specification. |
| requestedExecutionDate      | ISODate            | optional   | If contained, the payments contained in this bulk will be executed at the addressed date. This field may not be used together with the field requestedExecutionTime.                                                                                                                  |
| requestedExecutionTime      | ISODateTime        | optional   | If contained, the payments contained in this bulk will be executed at the addressed Date/Time. This field may not be used together with the field requestedExecutionDate.                                                                                                             |
| payments                    | Bulk Entry         | mandatory  | The Bulk Entry Type is a type which follows the JSON formats for the supported products for single payments, excluding the data elements: debetorAccount, requestedExecutionDate, requestedExecutionTime. Those three data elements may not be contained in any bulk entry.           |
