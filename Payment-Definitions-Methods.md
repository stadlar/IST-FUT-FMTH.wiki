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

### [[Transaction Status|Payment-Definitions-Transaction-Status]]
Check the status of payment initiation.

### [[Payment Cancellation|Payment-Definitions-Payment-Cancellation]]
It initiates the cancellation of a payment. Depending on the payment-service, the payment-product and the ASPSP's implementation, this TPP call might be sufficient to cancel a payment. If authorisation of the payment cancellation is mandated by the ASPSP, a corresponding hyperlink will be contained in the response message. These two cases will be separated also in using different 2xx HTTP response codes

### [[Cancellation Authorisation Sub-Resources|Payment-Definitions-Cancellation Authorisation Sub-Resources]]
Will deliver an array of resource identifications to all generated cancellation authorisation sub-resources.