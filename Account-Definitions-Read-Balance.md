# Read Balance

## Request

### Path Parameters

| Attribute   |  | Type    |  | Description                                                                                                                                                                                                                                                                |
|-------------|--|---------|--|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| account-id  |  | String  |  | This identification is denoting the addressed account. The account-id is retrieved by using a "Read Account List" call. The account-id is the "resourceId" attribute of the account structure. Its value is constant at least throughout the lifecycle of a given consent. |

### Request Header

| Attribute       | Type    | Condition    | Description                                                                                                                                                                                                  |
|-----------------|---------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-ID    | UUID    | Mandatory    | ID of the request, unique to the call, as determined by the initiating party.                                                                                                                                |
| Consent-ID      | String  | Mandatory    | Shall be contained since "Establish Consent Transaction" was performed via this API before.                                                                                                                  |
| PSU-IP-Address  | String  | Conditional  | The forwarded IP Address header field consists of the corresponding HTTP request IP Address field between PSU and TPP. It shall be contained if and only if this request was actively initiated by the PSU.  |
| Authorization   | String  | Conditional  | Is contained only, if an OAuth2 based authentication was performed in a pre-step or an OAuth2 based SCA was performed in the related consent authorization.                                                  |

### Request Body

No request body

## Response

### Response Header

| Attribute     | Type  | Condition  | Description                                                                   |
|---------------|-------|------------|-------------------------------------------------------------------------------|
| X-Request-ID  | UUID  | Mandatory  | ID of the request, unique to the call, as determined by the initiating party. |

### Response Body

| Attribute     | Type               | Condition  | Description                                                                                   |
|---------------|--------------------|------------|-----------------------------------------------------------------------------------------------|
| X-Request-ID  | UUID               | Mandatory  | ID of the request, unique to the call, as determined by the initiating party.                 |
| account       | Account Reference  | optional   | Identifier of the addressed account.                                                          |
| balances      | Array of Balance   | Mandatory  | A list of balances regarding this account, e.g. the current balance, the last booked balance. |

### Response Code

HTTP Response Code equals 200.

#### Example
```
GET /v1/accounts/{account-id}/balances

*Request*
 

*Response*
{
  "account": {"iban": "FR7612345987650123456789014"},
  "balances":[
    {
      "balanceType": "closingBooked", 
      "balanceAmount": {"currency": "EUR", "amount": "500.00"},
      "referenceDate": "2017-10-25"
    },
  {
    "balanceType": "expected",
    "balanceAmount": {"currency": "EUR","amount": "900.00"},
    "lastChangeDateTime": "2017-10-25T15:30:35.035Z"
  }]
}
```