## Payment Methods

### Payment Service
```
Possible values are:
* payments
* bulk-payments
* periodic-payments
```

### [[Payment Initiation|Payment-Definitions-Payment-Initiation]]
```
Description: Creates a payment initiation request at the ASPSP.
Url: /v1/{payment-service}/{payment-product}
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
