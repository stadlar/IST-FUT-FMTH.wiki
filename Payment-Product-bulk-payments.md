## Payment Product
```
Possible values are:
* Icelandic Domestic Credit Transfer (Account -> Account)
* Icelandic Domestic Claim Payment (Account -> Claim)
* Icelandic Domestic Card Top-up (Account -> Credit card)
```
### Attributes/Rules
* **paymentInformationId**:
  * Description: Define custom batch id, used to join two or more batches.
  * Values:
    * **New**: batch is created
    * **Existing**: Transactions are added to an existing batch

### Icelandic Domestic Credit Transfer
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **batchBookingPreferred** (Boolean): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example
```
Url: /v1/bulk-payments/icelandic-domestic-credit-transfer

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "creditorAccount": {"iban": "IS02100100109307118603"},
        "debtorAccount": {"iban": "IS40100100103307118608"},
        "remittanceInformationUnstructured": "Ref Number Merchant"
      }
    ]
}
```

### Icelandic Domestic Claim Payment (Account -> Claim)
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **batchBookingPreferred** (Boolean): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example
```
Url: /v1/bulk-payments/icelandic-domestic-claim-payment

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "creditorAccount": {"bban": "02100100109307118603"},
        "debtorAccount": {"iban": "IS40100100103307118608"}
      }
    ]
}
```

### Icelandic Domestic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **batchBookingPreferred** (Boolean): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example 1
```
Url: /v1/bulk-payments/icelandic-domestic-credit-card-deposit

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "creditorAccount": {"maskedPan": "4512********1234"},
        "debtorAccount": {"iban": "IS40100100103307118608"},
        "ultimateCreditor": "123456-1234"
      }
    ]
}
```

#### Example 2
```
Url: /v1/bulk-payments/icelandic-domestic-credit-card-deposit

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
      {
        "endToEndIdentification": "278f475b-cfd2-4247-b330-cabfb10f2721",
        "instructedAmount": {"currency": "ISK", "amount": "555"},
        "creditorAccount": {"pan": "1234567890"},
        "debtorAccount": {"iban": "IS40100100103307118608"}
      }
    ]
}
```