# Confirmation of Funds Consent Request

## Request

### Path Parameters
...

### Request Header
...

### Request Body
| Attribute                 | Type                              | Condition    | Description |
|-----------------|-------------------|--------------|---------------------------------------|
| account         | Account Reference | Mandatory    | Account, where the confirmation of funds service is aimed to be submitted to.|
| cardNumber      | Max35Text | Optional    | Card Number of the card issued by the PIISP. Should be delivered if available.|
| cardExpiryDate  | ISODate   | Optional    | Expiry date of the card issued by the PIISP.|
| cardInformation  | Max140Text  | Optional    | Additional explanation for the card product.|
| registrationInformation  | Max140Text  | Optional    | Additional information about the registration process for the PSU, e.g. a reference to the TPP / PSU contract.|

## Response

### Response Header
...

### Response Body
...

### Response Code

HTTP Response Code equals 201.

#### Example
```
POST /v2/consents/confirmation-of-funds

*Request*

POST https://api.testbank.com/v2/consents/confirmation-of-funds
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7756
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:37 GMT
{
  "account": { "iban": "IS40100100103307118608" },
  "cardNumber": "1234567891234",
  "cardExpiryDate": "2020-12-31",
  "cardInformation": "MyMerchant Loyalty Card",
  "registrationInformation": "Your contract Number 1234 with MyMerchant is completed with the registration with your bank."
}

*Response*
HTTP/1.x 201 Created
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
ASPSP-SCA-Approach: REDIRECT
Date: Sun, 06 Aug 2017 15:05:47 GMT
Location: "v2/consents/confirmation-of-funds/1234-wertiq-983"
Content-Type: application/json
{
  "consentStatus": "received",
  "consentId": "1234-wertiq-983",
  "_links": {
    "scaRedirect": {"href": "https://www.testbank.com/authentication/1234-wertiq-983"},
    "status": {"href": "/v2/consents/confirmation-of-funds/1234-wertiq-983/status"},
    "scaStatus": {"href": "v2/consents/confirmation-of-funds/1234-wertiq-983/ authorisations/123auth567"}
  }
}

```