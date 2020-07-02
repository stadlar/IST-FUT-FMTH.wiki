## Payment Product
```
Possible values are:
* Icelandic Credit Transfer (Account -> Account)
* Icelandic Claim Payment (Account -> Claim)
* Icelandic Card Top-up (Account -> Credit card)
```
### Attributes/Rules
* **paymentInformationId**:
  * Description: Define custom batch id, used to join two or more batches.
  * Values:
    * **New**: batch is created
    * **Existing**: Transactions are added to an existing batch

### Icelandic Credit Transfer
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **debtorAccount** (Account Reference): **optional**
* **currency** (Currency): **optional**
* **confidentiality** (Boolean): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example
```
Url: /v1/bulk-payments/icelandic-credit-transfer

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "debtorAccount": {
         "iban": "IS110100260000010208714669"
    },
    "confidentiality": false,
    "payments": [
    {
        "endToEndIdentification": "Short description",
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
    }]
}
```

### Icelandic Claim Payment (Account -> Claim)
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **batchBookingPreferred** (Boolean): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example
```
Url: /v1/bulk-payments/icelandic-claim-payment

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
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
        }
    }]
}
```

### Icelandic Credit Card Deposit (Account -> Credit card)
* **endToEndIdentification** (Max35Text): **optional**
* **paymentInformationId** (Max35Text): **optional**
* **batchBookingPreferred** (Boolean): **optional**
* **requestedExecutionDate** (ISODate): **optional**
* **requestedExecutionTime** (ISODateTime): **optional**
* **payments** (Bulk Entry): **mandatory** Same structure as [[Payment Product|Payment-Product]] except (requestedExecutionDate and requestedExecutionTime)

#### Example 1
```
Url: /v1/bulk-payments/icelandic-credit-card-deposit

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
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
        "ultimateCreditorId": "123456-1234"
	"instructedAmount": {
            "amount": 99123
        },
        "icelandicPurpose": {"code": "03"},
        "remittanceInformationUnstructured": "My description",
	"remittanceInformationStructured": {
            "reference": "ABC (16 char)"
        }
    }]
}
```

#### Example 2
```
Url: /v1/bulk-payments/icelandic-credit-card-deposit

{
    "paymentInformationId": "278f475b-cfd2-4247-b330-cabfb10f2721",
    "batchBookingPreferred": true,
    "requestedExecutionDate": "2020-08-01",
    "payments": [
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
	"instructedAmount": {
            "amount": 99123
        },
        "icelandicPurpose": {"code": "03"},
        "remittanceInformationUnstructured": "My description",
	"remittanceInformationStructured": {
            "reference": "ABC (16 char)"
        }
    }]
}
```