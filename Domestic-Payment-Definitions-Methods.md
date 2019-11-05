## /v1/{payment-service}/{payment-product}

```
[Post] /v1/{payment-service}/{payment-product}

        This method is used to initiate a payment at the ASPSP.
      
        ## Variants of Payment Initiation Requests
        
        This method to initiate a payment initiation at the ASPSP can be sent with either a JSON body or an pain.001 body depending on the payment product in the path.
        
        There are the following **payment products**:
        
          - Payment products with payment information in *JSON* format:
            - ***sepa-credit-transfers***
            - ***instant-sepa-credit-transfers***
            - ***target-2-payments***
            - ***cross-border-credit-transfers***
          - Payment products with payment information in *pain.001* XML format:
            - ***pain.001-sepa-credit-transfers***
            - ***pain.001-instant-sepa-credit-transfers***
            - ***pain.001-target-2-payments***
            - ***pain.001-cross-border-credit-transfers***
        
        Furthermore the request body depends on the **payment-service**
          * ***payments***: A single payment initiation request.
          * ***bulk-payments***: A collection of several payment iniatiation requests.
          
            In case of a *pain.001* message there are more than one payments contained in the *pain.001 message.
            
            In case of a *JSON* there are several JSON payment blocks contained in a joining list.
          * ***periodic-payments***: 
            Create a standing order initiation resource for recurrent i.e. periodic payments addressable under {paymentId} 
             with all data relevant for the corresponding payment product and the execution of the standing order contained in a JSON body. 
        
        This is the first step in the API to initiate the related recurring/periodic payment.
          
        ## Single and mulitilevel SCA Processes
        
        The Payment Initiation Requests are independent from the need of one ore multilevel 
        SCA processing, i.e. independent from the number of authorisations needed for the execution of payments. 
        
        But the response messages are specific to either one SCA processing or multilevel SCA processing. 
        
        For payment initiation with multilevel SCA, this specification requires an explicit start of the authorisation, 
        i.e. links directly associated with SCA processing like 'scaRedirect' or 'scaOAuth' cannot be contained in the 
        response message of a Payment Initation Request for a payment, where multiple authorisations are needed. 
        Also if any data is needed for the next action, like selecting an SCA method is not supported in the response, 
        since all starts of the multiple authorisations are fully equal. 
        In these cases, first an authorisation sub-resource has to be generated following the 'startAuthorisation' link.
```