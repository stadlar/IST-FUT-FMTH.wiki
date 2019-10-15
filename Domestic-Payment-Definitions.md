## Inngangur

### Bakgrunnur

..

### Skilgreining á innlendum greiðslum

..

### Uppbygging skjalsins

..

### Saga skjalsins

..

## JSON uppbygging á innlendri greiðsluafurð og innlendar viðbætur á SCT

..

## Gagnaþáttur skilgreining

| Data Element  | Type          | SCT Core: Icelandic Domestic CT | SCT INST Core | Target2 Paym Core | Cross Border CT Core |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| endToEndIdentification             | Max35Text         | n.a.          |               |               |               |
| debtorAccount                      | Account Reference | mandatory     |               |               |               |
| ultimateDebtor                     | Max70Text         | Optional      |               |               |               |
| instructedAmount                   | Amount            | mandatory     |               |               |               |
| creditorAccount                    | Account Reference | mandatory     |               |               |               |
| creditorAgent                      | BICFI             | Optional      |               |               |               |
| creditorName                       | Max70Text         | mandatory     |               |               |               |
| creditorAddress                    | Address           | Optional      |               |               |               |
| ultimateCreditor                   | Max70Text         | Optional      |               |               |               |
| purposeCode                        | Purpose Code      | Optional      |               |               |               |
| remittanceInformation Unstructured | Max140Text        | Optional      |               |               |               |
| remittanceInformation Structured   | Remittance        | Optional      |               |               |               |
| requestedExecutionDate             | ISODate           | Optional      |               |               |               |
| requestedExecutionTime             | ISODateTime       | n.a.          |               |               |               |
