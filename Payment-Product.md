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

#### Example
```
Url: /v1/{payment-service}/icelandic-domestic-credit-transfer

{
    "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "instructedAmount": {"currency": "EUR", "amount": "123.50"},
    "debtorAccount": {"iban": "DE40100100103307118608"},
    "creditorName": "Merchant123",
    "creditorAccount": {"iban": "DE02100100109307118603"},
    "remittanceInformationUnstructured": "Ref Number Merchant"
}
```