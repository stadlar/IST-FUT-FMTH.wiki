## Inngangur

### Bakgrunnur

Markmið þessa skjals er að tryggja stöðlun á rafrænum bankasamskiptum hérlendis sem eru ennfremur í samræmi við alþjóðlega staðla. Notaður er Berlin-group tækniskilgreining fyrir Open banking og ISO 20022 skeyti á JSON formi.
* Payment Initiation Service (PIS) til að vera starfrækt af greiðslumiðlunarþjónustuaðila (PISP) TPP eins og skilgreint er í 66. gr. [PSD2]
* Account Information Service (AIS) til að vera starfrækt af reikningsþjónustuaðila (AISP) TPP eins og skilgreint er í 67. gr. [PSD2], og
* Confirmation of the Availability of Funds service til að vera notað fyrir greiðslumiðlun (PIISP) TPP eins og skilgreint er í 65. gr. [PSD2].
Til að reka nýju þjónustuna þarf TPP að fá aðgang að reikningi PSU sem venjulega er stjórnað af öðrum PSP sem heitir ASPSP (Account Service Service Payment Service Provider). 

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
