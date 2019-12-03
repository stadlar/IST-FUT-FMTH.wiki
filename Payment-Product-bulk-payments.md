## Payment Product
```
Possible values are:
* Icelandic Domestic Credit Transfer (Account -> Account)
* Icelandic Domestic Claim Payment (Account -> Claim)
* Icelandic Domestic Card Top-up (Account -> Credit card)
```

### Icelandic Domestic Credit Transfer
*  **batchBookingPreferred** (Boolean): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments* (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (debtorAccount,requestedExecutionDate and requestedExecutionTime)

#### Example
```
Url: /v1/bulk-payments/icelandic-domestic-credit-transfer

{
    "batchBookingPreferred": true,
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "creditorAccount": {"iban": "IS02100100109307118603"},
        "remittanceInformationUnstructured": "Ref Number Merchant"
      }
    ]
}
```

### Icelandic Domestic Claim Payment (Account -> Claim)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**

#### Example
```
Url: /v1/{payment-service}/icelandic-domestic-claim-payment

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"bban": "02100100109307118603"},
}
```

### Icelandic Domestic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **debtorAccount** (incl. type) (Account Reference): **mandatory**
* **instructedAmount** (inc. Curr.) (Amount): **mandatory**
* **creditorAccount** (Account Reference): **mandatory**
* **remittanceInformationUnstructured** (Max140Text): **optional**
* **ultimateCreditor** (Max140Text): **optional**

#### Example 1
```
Url: /v1/{payment-service}/icelandic-domestic-credit-card-deposit

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"maskedPan": "4512********1234"},
    "ultimateCreditor": "123456-1234"
}
```

#### Example 2
```
Url: /v1/{payment-service}/icelandic-domestic-credit-card-deposit

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "ISK", "amount": "555"},
    "debtorAccount": {"iban": "IS40100100103307118608"},
    "creditorAccount": {"pan": "1234567890"}
}
```