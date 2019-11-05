## Payment Methods

### Payment Initiation
```
Url: /v1/{payment-service}/{payment-product}
[post] This method is used to initiate a payment at the ASPSP.
* Input: paint.001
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

```
/v1/{payment-service}/{payment-product}/{paymentId}/cancellation-authorisations
[POST] Start the authorization process for the cancellation of the addressed payment
[GET] Will deliver an array of resource identifications to all generated cancellation authorization sub-resources.
```

```
/v1/{payment-service}/{payment-product}/{paymentId}/cancellation-authorisations/{cancellationId}
[GET] Read the SCA status of the payment cancellation authorisation.
[PUT] Update PSU Data for payment initiation cancellation
```
