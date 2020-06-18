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
* **debtorId**: (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **ultimateDebtor** (Max70Text): **optional**
* **ultimateDebtorId** (Max35Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **ultimateCreditorId** (Max35Text): **optional**
* **icelandicPurpose** (icelandicPurpose): **optional**
* **remittanceInformationUnStructured** (Max70Text): **optional**
* **requestedExecution** (Date): **optional**
* **partialPayment** (Boolean): **n.a.**


#### Example
```
Url: 
/v1/{payment-service}/credit-transfer

{
    "endToEndIdentification": "Short description",
	"debtorId": "0208714669",
	"debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
    "creditorId": "0208714669",
	"creditorAccount": {
        "iban": "IS710100261234560208714669"
    },
	"instructedAmount": {
        "amount": 99123
    },
    "icelandicPurpose": {"code": "03"},
    "remittanceInformationUnstructured": "My description",
	"remittanceInformationStructured": {
      "reference": "ABC (16 char)"
    }
}
```

### Icelandic Domestic Claim Payment (Account -> Claim)

* **endToEndIdentification** (Max35Text): **optional**
* **debtorId**: (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **ultimateDebtor** (Max70Text): **optional**
* **ultimateDebtorId** (Max35Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **ultimateCreditorId** (Max35Text): **optional**
* **icelandicPurpose** (icelandicPurpose): **optional**
* **remittanceInformationUnStructured** (Max70Text): **optional**
* **requestedExecution** (Date): **optional**
* **partialPayment** (Boolean): **mandatory**

#### Example
```
Url:
/v1/{payment-service}/claim-payment

{
    "endToEndIdentification": "Short description",
	"debtorId": "0208714669",
	"debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
	"creditorId": "5205161230",
	"creditorAccount": {
        "bban": "02100100109307118603+20201001"
    },
	"instructedAmount": {
        "currency": "ISK",
        "amount": 99123
    },
    "ultimateDebtorId": "0808714569",
    "ultimateDebtor": "Jón Jónsson (Real payer)",
    "ultimateCreditorId": "0109722329",
    "ultimateCreditor": "Páll Pálsson (Real receiver)",
    "partialPayment": true,
    "icelandicPurpose": {"code": "03"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
      "reference": "ABC (16 char)"
    }
}
```

### Icelandic Domestic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorId**: (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **ultimateDebtor** (Max70Text): **optional**
* **ultimateDebtorId** (Max35Text): **optional**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **creditorId** (Max35Text): **optional**
* **ultimateCreditor** (Max70Text): **optional**
* **ultimateCreditorId** (Max35Text): **optional**
* **icelandicPurpose** (icelandicPurpose): **optional**
* **remittanceInformationUnStructured** (Max70Text): **optional**
* **requestedExecution** (Date): **optional**
* **partialPayment** (Boolean): **n.a.**

#### Example 1
```

Url: 
/v1/{payment-service}/credit-card-deposit

{
    "endToEndIdentification": "Short description",
	"debtorId": "0208714669",
	"debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
	"creditorId": "0208714669",
	"creditorAccount": {
        "pan": "12345678"
    },
	"instructedAmount": {
        "currency": "ISK",
        "amount": 78698
    },
    "partialPayment": true,
    "icelandicPurpose": {"code": "87"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
        "reference": "ABC (16 char)"
    }
}
```

#### Example 2
```
Description: Deposti 555 ISK to credit card by using PanId
Url: /v1/{payment-service}/credit-card-deposit

{
    "endToEndIdentification": "Short description",
	"debtorId": "0208714669",
	"debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
    	"creditorId": "0208714669",
	"creditorAccount": {
        "maskedPan": "4512********1234"
    },
	"instructedAmount": {
        "currency": "ISK",
        "amount": 78698
    },
    "partialPayment": true,
    "icelandicPurpose": {"code": "87"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
        "reference": "ABC (16 char)"
    }
}
```