# Read Transaction Details

## Request

### Path Parameters

| Attribute      | Type    | Description                                                                                                   |
|----------------|---------|---------------------------------------------------------------------------------------------------------------|
| account-id     | String  | This identification is denoting the addressed account, where the transaction has been performed.              |
| transactionId  | String  | This identification is given by the attribute transactionId of the corresponding entry of a transaction list. |

### Request Header

| Attribute       | Type    | Condition    | Description                                                                                                                                                                                                  |
|-----------------|---------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID    | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                |
| PSU-IP-Address  | String  | Conditional  | The forwarded IP Address header field consists of the corresponding HTTP request IP Address field between PSU and TPP. It shall be contained if and only if this request was actively initiated by the PSU.  |
| Consent-ID      | String  | Mandatory    |                                                                                                                                                                                                              |
| Authorization   | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the related consent authorization.                                                  |

### Request Body

No request body

## Response

### Response Header

| Attribute     | Type    | Condition  | Description                                                                   |
|---------------|---------|------------|-------------------------------------------------------------------------------|
| Content-Type  | String  | Mandatory  | Possible values are: application/json                                         |
| X-Request-ID  | UUID    | Mandatory  | ID of the request, unique to the call, as determined by the initiating party. |

### Response Body

| Attribute            | Type          | Condition  | Description  |
|----------------------|---------------|------------|--------------|
| transactionsDetails  | Transactions  | Optional   | .            |

### Response Code

.

#### Example
```
GET /v1/accounts/{account-id}/transactions/{transactionId}

*Request*
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7757
Date: Sun, 06 Aug 2017 15:05:46 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7757
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "transactionsDetails":
  {
    "transactionId": "1234567",
    "creditorId": "1234567890",
    "creditorName": "Jón Jónsson",
    "creditorAccount": {"iban": "IS67100100101306118605"},
    "mandateId": "Mandate-2019-12-20-1234",
    "transactionAmount": {"currency": "IS", "amount": "-256"},
    "bookingDate": "2017-10-25",
    "valueDate": "2017-10-26",
    "purposeCode": "Transfer",
    "remittanceInformationUnstructured": "Description visible to debtor and creditor", 
    "remittanceInformationStructuredArray": [
      { "referencetype": "short", "referenceissuer": "", "reference": "RF67123456780" },
      { "referencetype": "long", "referenceissuer": "", "reference": "RF67123456780" }
    ],
    "bankTransactionCode": "PMNT-RCVD-ESDD",
    "terminalId": "<contract id>",
    "cardAcceptorId": "<contractor id>",
    "merchantCategoryCode": "1234",
    "
  }
}
```