# Consent Get Consent Request

## Request

### Path Parameters

| Attribute  | Type    | Description                                                  |
|------------|---------|--------------------------------------------------------------|
| consentId  | String  | The consent identification assigned to the created resource. |

### Request Header

(see previous)

### Request Body

No Request Body

## Response

### Response Header

(see previous)

### Response Body

| Attribute           | Type            | Condition  | Description                                                                                                                                                             |
|---------------------|-----------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| access              | Account         | Mandatory  |                                                                                                                                                                         |
| recurringIndicator  | Boolean         | Mandatory  |                                                                                                                                                                         |
| validUntil          | ISODate         | Mandatory  |                                                                                                                                                                         |
| frequencyPerDay     | Integer         | Mandatory  |                                                                                                                                                                         |
| lastActionDate      | ISODate         | Mandatory  | This date is containing the date of the last action on the consent object either through the XS2A interface or the PSU/ASPSP interface having an impact on the status.  |
| consentStatus       | Consent Status  | Mandatory  | The status of the consent resource.                                                                                                                                     |
| _links              | Links           | Optional   | Type of links recommended for this response is "account" and/or "cardAccount", depending on the nature of the consent.                                                  |

### Response Code

HTTP Response Code equals 200.

#### Example
```
GET /v1/consents/{consentId}

*Request*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "access": { "balances":
    [
      {"iban": "DE2310010010123456789"}
    ],
    "transactions": [
      {"iban": "DE2310010010123456789"},
      {"pan": "123456xxxxxx3457"}]
    },
    "recurringIndicator": true,
    "validUntil": "2017-11-01",
    "frequencyPerDay": "4",
    "consentStatus": "valid",
    "_links": {"account": {"href": "/v1/accounts"}}
}

*Response*

```
