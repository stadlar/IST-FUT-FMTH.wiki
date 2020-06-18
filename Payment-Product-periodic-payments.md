## Payment Product
```
Possible values are:
* Icelandic Domestic Credit Transfer (Account -> Account)
* Icelandic Domestic Claim Payment (Account -> Claim)
* Icelandic Domestic Card Top-up (Account -> Credit card)
```

### Icelandic Domestic Credit Transfer
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **remittanceInformationUnstructured** (Max140Text): **optional**
* **startDate** (ISODate): **Mandatory**
* **executionRule** (String): **Optional**
* **endDate** (ISODate): **Optional**
* **frequency** (Frequency Code): **Mandatory**
* **dayOfExecution** (Max2Text): **Conditional**

#### Example
```
Url: /v1/periodic-payments/icelandic-domestic-credit-transfer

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
    },
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```

### Icelandic Domestic Claim Payment (Account -> Claim)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **startDate** (ISODate): **Mandatory**
* **executionRule** (String): **Optional**
* **endDate** (ISODate): **Optional**
* **frequency** (Frequency Code): **Mandatory**
* **dayOfExecution** (Max2Text): **Conditional**

#### Example
```
Url: /v1/periodic-payments/icelandic-domestic-claim-payment

{
    "endToEndIdentification": "Short description",
    "debtorId": "0208714669",
    "debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
    "creditorId": "0208714669",
    "creditorAccount": {
        "bban": "02100100109307118603"
    },
    "instructedAmount": {
        "amount": 99123
    },
    "icelandicPurpose": {"code": "03"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
      "reference": "ABC (16 char)"
    },
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```

### Icelandic Domestic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **remittanceInformationUnstructured** (Max140Text): **optional**
* **ultimateCreditor** (Max140Text): **optional**
* **startDate** (ISODate): **Mandatory**
* **executionRule** (String): **Optional**
* **endDate** (ISODate): **Optional**
* **frequency** (Frequency Code): **Mandatory**
* **dayOfExecution** (Max2Text): **Conditional**

#### Example 1
```
Url: /v1/periodic-payments/icelandic-domestic-credit-card-deposit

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
    "ultimateCreditorId": "123456-1234",
    "instructedAmount": {
        "amount": 99123
    },
    "icelandicPurpose": {"code": "03"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
      "reference": "ABC (16 char)"
    },
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```

#### Example 2
```
Url: /v1/periodic-payments/icelandic-domestic-credit-card-deposit

{
    "endToEndIdentification": "Short description",
    "debtorId": "0208714669",
    "debtorAccount": {
        "iban": "IS110100260000010208714669"
    },
    "creditorId": "0208714669",
    "creditorAccount": {
        "pan": "1234567890"
    },
    "ultimateCreditorId": "123456-1234",
    "instructedAmount": {
        "amount": 99123
    },
    "icelandicPurpose": {"code": "03"},
    "remittanceInformationUnstructured": "My description",
    "remittanceInformationStructured": {
      "reference": "ABC (16 char)"
    },
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```