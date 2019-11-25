# Read Account List

## Request

### Query Parameters

| Attribute    | Type     | Condition  | Description                                                                                                                                                                                                                     |
|--------------|----------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| withBalance  | Boolean  | Optional   | If contained, this function reads the list of accessible payment accounts including the booking balance, if granted by the PSU in the related consent and available by the ASPSP. This parameter might be ignored by the ASPSP. |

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
| accounts   | Array of Account Details  | Mandatory  | |

### Response Code

.

#### Example
```
GET /v1/accounts {query-parameters}

*Request*
 

*Response*
{"accounts":
  [
    {
      "resourceId": "3dc3d5b3-7023-4848-9853-f5400a64e80f", 
      "iban": "DE2310010010123456788", 
      "currency": "EUR",
      "product": "Girokonto",
      "cashAccountType": "CACC",
      "name": "Main Account",
      "_links": {
        "balances": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e80f/balances"},
        "transactions": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e80f/transactions"}}
    },
    {
      "resourceId": "3dc3d5b3-7023-4848-9853-f5400a64e81g",
      "iban": "DE2310010010123456788",
      "currency": "USD",
      "product": "Fremdwährungskonto",
      "cashAccountType": "CACC",
      "name": "US Dollar Account",
      "_links": {
        "balances": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e81g/balances"},
        "transactions": {"href": "/v1/accounts/3dc3d5b3-7023-4848-9853-f5400a64e81g/transactions"} }
      }
]}
```