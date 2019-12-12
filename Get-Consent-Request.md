# Get Consent Request

## Request

### Path Parameters
...

### Request Header
...

## Response

### Response Header
...

### Response Body
...

### Response Code

HTTP Response Code equals 201.

#### Example
```
GET /v2/consents/confirmation-of-funds/{consentId}

*Request*

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "account": { "iban": "IS40100100103307118608" },
  "cardNumber": "1234567891234",
  "cardExpiryDate": "2020-12-31",
  "cardInformation": "MyMerchant Loyalty Card",
  "consentStatus": "valid"
}

```