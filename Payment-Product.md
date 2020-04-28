## Payment Product

The request header requires the header field 'X-Request-ID'. The field is a unique value for the TPP and can be used to get the 'paymentId' for payment instruction already created by TPP. 

```
Possible values for Icelandic Domestic products are:
* Icelandic Domestic Credit Transfer (Account -> Account)
  * In url use /credit-transfer/
* Icelandic Domestic Claim Payment (Account -> Claim)
  * In url use /claim-payment/
* Icelandic Domestic Credit Card Deposit (Account -> Credit card)
  * In url use /credit-card-deposit/
```

### Credit Transfer
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **debtorId** (Max35Text): **optional**
* **ultimateDebtor** (Max70Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **purposeCode** (Purpose Code): **optional**
* **remittanceInformationUnstructured** (Max140Text): **optional**
* **remittanceInformationUnStructuredArray** (Array of Max140Text): **optional**
* **requestedExecution** (Date ISODate): **optional**
* **partialPayment** (Boolean): **n/a**


#### Example
```
Description: 
Transfer 555 ISK from IBAN IS40100100103307118608 to IBAN IS02100100109307118603

Url: 
/v1/{payment-service}/credit-transfer

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"iban": "IS02100100109307118603"},
    "purposeCode": "Transfer",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ]
}
```

### Icelandic Domestic Claim Payment (Account -> Claim)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **debtorId** (Max35Text): **optional**
* **ultimateDebtor** (Max70Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **purposeCode** (Purpose Code): **optional**
* **remittanceInformationUnStructuredArray** (Array of Max70Text): **optional**
* **requestedExecution** (Date ISODate): **optional**
* **partialPayment** (Boolean): **mandatory**

#### Example
```
Description: 
Claim 02100100109307118603+20191201 from using funds 
from IBAN IS40100100103307118608. Because "Partial payment" is allowed, 
the instructed amount does not need to be the same as the claim amount. 

Url:
/v1/{payment-service}/claim-payment

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"bban": "02100100109307118603+20191201"},
    "ultimateDebtor": "123456-1234",
    "partialPayment": true,
    "purposeCode": "Claim",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ]
}
```

### Icelandic Domestic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **debtorId** (Max35Text): **optional**
* **ultimateDebtor** (Max70Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **purposeCode** (Purpose Code): **optional**
* **remittanceInformationStructuredArray** (Array of Max70Text): **optional**
* **requestedExecution** (Date ISODate): **optional**
* **partialPayment** (Boolean): **n/a**

#### Example 1
```
Description: 
Deposit 555 ISK to credit card by using the masked card number and 'Kennitala'

Url: 
/v1/{payment-service}/credit-card-deposit

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"maskedPan": "4512********1234"},
    "ultimateCreditor": "1234561239",
    "purposeCode": "Transfer",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ]
}
```

#### Example 2
```
Description: Deposti 555 ISK to credit card by using PanId
Url: /v1/{payment-service}/credit-card-deposit

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"pan": "1234567890"},
    "purposeCode": "Transfer",
    "ultimateDebtor": "0101714569",                                     
    "remittanceInformationStructured": { 
      "referenceissuer": "RF67123456780",                               
      "reference": "RF67123456780" }                                     
    "remittanceInformationUnstructured": "Sýnilegt báðum aðilum",       
    "remittanceInformationUnStructuredArray": [                         
      { "Fyrir greiðanda" }                                             
    ]
}
```