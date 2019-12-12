# Read Account Details

## Request

### Query Parameters

| Attribute    | Type     | Condition  | Description                                                                                                                                                                                                       |
|--------------|----------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| withBalance  | Boolean  | Optional   | If contained, this function reads the details of the addressed account including the booking balance, if granted by the PSU's consent and if supported by ASPSP. This data element might be ignored by the ASPSP. |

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

| Attribute  | Type                      | Condition  | Description  |
|------------|---------------------------|------------|--------------|
| account   | Account Detail  | Mandatory  | |

### Response Code

.

#### Example
```
GET /v1/accounts/{account-id} {query-parameters}

*Request*
 

*Response*
{
  "account":
    {
      "resourceId": "3dc3d5b3-7023-4848-9853-f5400a64e80f",
      "iban": "FR7612345987650123456789014",
      "currency": "ISK",
      "product": "Multicurrency Account",
      "cashAccountType": "CACC",
      "name": "Aggregation Account",
      "status": "enabled",
      "creditLimit": { "currency": "ISK", "amount": "15000" },
      "balances": [
        {
          "balanceType": "authorised",
          "balanceAmount": { "currency": "EUR", "amount": "14355.78" }
        },{
          "balanceType": "openingBooked",
          "balanceAmount": { "currency": "EUR", "amount": "4175.86" }
        }
      ],
      "_links": {
        "balances": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e80f/balances"},
        "transactions": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e80f/transactions"}
      }
    }
}
```