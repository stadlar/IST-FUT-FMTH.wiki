# Consent Request on Dedicated Accounts

## Request

### Path Parameters

| Attribute   |  Type    | Description |                                                                                                                                                                                                                                                          
|-------------|----------|-------------|
| account-id  |  String  |  This identification is denoting the addressed account. The account-id is retrieved by using a "Read Account List" call. The account-id is the "resourceId" attribute of the account structure. Its value is constant at least throughout the lifecycle of a given consent. |

### Query Parameters
| Attribute           | Type     | Condition                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|---------------------|----------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dateFrom            | ISODate  | Conditional                            | Starting date (inclusive the date dateFrom) of the transaction list, mandated if no delta access is required. Might be ignored if a delta function is used. For booked transactions, the relevant date is the booking date. For pending transactions, the relevant date is the entry date, which may not be transparent neither in this API nor other channels of the ASPSP.                                                                  |
| dateTo              | ISODate  | Optional                               | End date (inclusive the data dateTo) of the transaction list, default is "now" if not given. Might be ignored if a delta function is used. For booked transactions, the relevant date is the booking date. For pending transactions, the relevant date is the entry date, which may not be transparent neither in this API nor other channels of the ASPSP.                                                                                   |
| entryReferenceFrom  | String   | Optional if supported by API provider  | This data attribute is indicating that the AISP is in favour to get all transactions after the transaction with identification entryReferenceFrom alternatively to the above defined period. This is a implementation of a delta access. If this data element is contained, the entries "dateFrom" and "dateTo" might be ignored by the ASPSP if a delta report is supported.                                                                 |
| bookingStatus       | String   | Mandatory                              | Permitted codes are "booked", "pending" and "both" "booked" shall be supported by the ASPSP. To support the "pending" and "both" feature is optional for the ASPSP, Error code if not supported in the online banking frontend                                                                                                                                                                                                                |
| deltaList           | Boolean  | Optional if supported by API provider  | This data attribute is indicating that the AISP is in favour to get all transactions after the last report access for this PSU on the addressed account. This is another implementation of a delta access-report. This delta indicator might be rejected by the ASPSP if this function is not supported. If this data element is contained, the entries "dateFrom" and "dateTo" might be ignored by the ASPSP if a delta report is supported. |
| withBalance         | Boolean  | Optional                               | If contained, this function reads the list of transactions including the booking balance, if granted by the PSU in the related consent and available by the ASPSP. This parameter might be ignored by the ASPSP.                                                                                                                                                                                                                              |


### Request Header

| Attribute       | Type    | Condition    | Description                                                                                                                                                                                                  |
|-----------------|---------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID    | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                |
| PSU-IP-Address  | String  | Conditional  | The forwarded IP Address header field consists of the corresponding HTTP request IP Address field between PSU and TPP. It shall be contained if and only if this request was actively initiated by the PSU.  |
| Consent-ID      | String  | Mandatory    |                                                                                                                                                                                                              |
| Authorization   | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the related consent authorization.                                                  |
| Accept          | String  | Optional     | The TPP can indicate the formats of account reports supported together with a prisonization following the HTTP header definition.                                                                            |

### Request Body

No request body

## Response

### Response Header

.

### Response Body

| Attribute     | Type               | Condition  | Description                                                                                                                                                                            |
|---------------|--------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| account       | Account Reference  | optional   | Identifier of the addressed account. Remark for Future: It is recommended to use this data element. The condition might change to "mandatory" in a next version of the specification.  |
| transactions  | Account Report     | Optional   | JSON based account report. This account report contains transactions resulting from the query parameters.                                                                              |
| balances      | Array of Balance   | Optional   | A list of balances regarding this account, which might be restricted to the current balance.                                                                                           |
| _links        | Links              | Optional   | A list of hyperlinks to be recognized by the TPP.                                                                                                                                      |

### Response Code

.

#### Example
```
GET /v1/accounts/{account-id}/transactions {query-parameters}

*Request*
 

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7757
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "account": {"iban":"DE2310010010123456788" },
  "transactions":
  {
    "booked":[
      {
        "transactionId": "1234567",
        "creditorName": "John Miles",
        "creditorAccount": {"iban": "DE67100100101306118605"},
        "transactionAmount": {"currency": "EUR", "amount": "256.67"},
        "bookingDate": "2017-10-25",
        "valueDate": "2017-10-26",
        "remittanceInformationUnstructured": "Example 1"
      },
      {
        "transactionId": "1234568",
        "debtorName": "Paul Simpson",
        "debtorAccount": {"iban": "NL76RABO0359400371"},
        "transactionAmount": {"currency": "EUR", "amount": "343.01"},
        "bookingDate": "2017-10-25",
        "valueDate": "2017-10-26",
        "remittanceInformationUnstructured": "Example 2"
      }],
    "pending":[
      {
        "transactionId": "1234569",
        "creditorName": "Claude Renault",
        "creditorAccount": {"iban": "FR7612345987650123456789014"},
        "transactionAmount": {"currency": "EUR", "amount": "-100.03"},
        "valueDate": "2017-10-26",
        "remittanceInformationUnstructured": "Example 3"
      }],
    "_links":
      {"account": {"href":"/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e80f"}}
  }
}
```