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
```