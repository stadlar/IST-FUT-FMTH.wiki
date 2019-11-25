# Consent Request on Dedicated Accounts

## Request

### Path Parameters
...

### Request Header

(see previous)

### Request Body

(see previous)

## Response

### Response Header

(see previous)

### Response Body

(see previous)

### Response Code

(see previous)

#### Example
```
POST /v1/consents

*Request*
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7756
PSU-IP-Address: 192.168.8.78
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:05:37 GMT
{
  "access": {"availableAccounts": "allAccounts"},
  "recurringIndicator": false,
  "validUntil": "2017-08-06",
  "frequencyPerDay": "1"
}

*Response*
(see previous)
```
