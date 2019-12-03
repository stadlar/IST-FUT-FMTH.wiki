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
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"iban": "IS02100100109307118603"},
    "remittanceInformationUnstructured": "Ref Number Merchant",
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
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"bban": "02100100109307118603"},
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
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"maskedPan": "4512********1234"},
    "ultimateCreditor": "123456-1234",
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
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"pan": "1234567890"},
    "startDate": "2020-03-01",
    "executionRule": "preceding",
    "frequency": "monthly",
    "dayOfExecution": "01"
}
```