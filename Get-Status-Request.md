# Get Status Request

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
GET /v2/consents/confirmation-of-funds/{consentId}/status

*Request*
GET https://api.testbank.com/v2/consents/confirmation-of-funds/qwer3456tzui7890/status
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:46 GMT

*Response*
HTTP/1.x 200 Ok
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
Date: Sun, 06 Aug 2017 15:05:47 GMT
Content-Type: application/json
{
  "consentStatus": "valid"
}

```