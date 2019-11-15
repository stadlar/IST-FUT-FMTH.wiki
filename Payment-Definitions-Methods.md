## Payment Methods

### Payment Service
```
Possible values are:
* payments
* bulk-payments
* periodic-payments
```

### [[Payment Initiation|Payment-Definitions-Payment-Initiation]]
Creates a payment initiation request at the ASPSP. 
```
Url: /v1/{payment-service}/{payment-product}

*Request*
POST https://api.testbank.com/v1/payments/sepa-credit-transfers
Content-Type: application/json
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
PSU-IP-Address: 192.168.8.78
PSU-GEO-Location: GEO:52.506931,13.144558
PSU-User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:54.0) Gecko/20100101 Firefox/54.0
Date: Sun, 06 Aug 2017 15:02:37 GMT
{
    "instructedAmount": {"currency": "EUR", "amount": "123.50"},
    "debtorAccount": {"iban": "DE40100100103307118608"},
    "creditorName": "Merchant123",
    "creditorAccount": {"iban": "DE02100100109307118603"},
    "remittanceInformationUnstructured": "Ref Number Merchant"
}

*Response (OAuth2 SCA approach)*
HTTP/1.x 201 Created
X-Request-ID: 99391c7e-ad88-49ec-a2ad-99ddcb1f7721
ASPSP-SCA-Approach: REDIRECT
Date: Sun, 06 Aug 2017 15:02:42 GMT
Location: https://www.testbank.com/psd2/v1/payments/sepa-credit-transfers/1234-wertiq-983
Content-Type: application/json
{
"transactionStatus": "RCVD",
"paymentId": "1234-wertiq-983",
"_links": {
    "scaOAuth": {
        "href": "https://www.testbank.com/oauth/.well-known/oauth-authorization-server"},
    "self": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983"},
    "status": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983/status"},
    "scaStatus": {
        "href": "/v1/payments/sepa-credit-transfers/1234-wertiq-983/authorisations/123auth456"}
    }
}
```

### Payment Information
```
Url: /v1/{payment-service}/{payment-product}/{paymentId}
[get] Get Payment Information
* Input: paymentId
[delete] Payment Cancellation
* Input: paymentId
```

### Status Report
```
Url: /v1/{payment-service}/{payment-product}/{paymentId}/status
[get] Check the transaction status of a payment initiation.
* Input: paymentId
```

### Payment Initiation Authorisation
```
Url: /v1/{payment-service}/{payment-product}/{paymentId}/authorisations
[post] Start the authorisation process for a payment initiation
* Input: paymentId
[get] Get Payment Initiation Authorisation Sub-Resources Request
* Input: paymentId
```

### Payment Authorisation
```
/v1/{payment-service}/{payment-product}/{paymentId}/authorisations/{authorisationId}
[GET] Read the SCA Status of the payment authorisation
* Input: paymentId, authorisationId
[PUT] Update PSU data for payment initiation
* Input: paymentId, authorisationId
```

### Authorisation cancellation
```
Url: /v1/{payment-service}/{payment-product}/{paymentId}/cancellation-authorisations
[post] Start the authorization process for the cancellation of the addressed payment
* Input: paymentId
[get] Will deliver an array of resource identifications to all generated cancellation authorisation sub-resources.
* Input: paymentId
```

### Cancellation Payment Status
```
Url: /v1/{payment-service}/{payment-product}/{paymentId}/cancellation-authorisations/{cancellationId}
[get] Read the SCA status of the payment cancellation authorisation.
* Input: paymentId, cancellationId
[put] Update PSU Data for payment initiation cancellation
* Input: paymentId, cancellationId
```
