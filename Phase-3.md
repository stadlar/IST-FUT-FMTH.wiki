## Iceland - Payment Products

| Data Element  | Type          | Icelandic SEPA-credit-transfers | Icelandic - Cross border credit transfers | 
| ------------- |:-------------:|:-------------:|:-------------:|
| endToEndIdentification                 | Max35Text           | Optional      | Optional      | 
| debtorAccount                          | Account Reference   | Mandatory     | Mandatory     |
| costDebtorAccount                      | Account Reference   | Optional      | Optional      |
| debtorId                               | Max35Text           | Optional      | Optional      |
| ultimateDebtor                         | Max70Text           | Optional      | Optional      |
| ultimateDebtorId                       | UltimateDebtorId    | Optional      | Optional      |
| instructedAmount                       | Amount              | Mandatory     | Mandatory     |
| creditorAccount                        | Account Reference   | Mandatory     | Mandatory     |
| creditorId                             | Max35Text           | Optional      | Optional      |
| creditorName                           | Max70Text           | Mandatory     | Mandatory     |
| creditorAddress                        | Address             | Mandatory     | Mandatory     |
| creditorAgent                          | Max35Text           | n/a           | Mandatory     | 
| ultimateCreditor                       | Max70Text           | Optional      | Optional      |
| ultimateCreditorId                     | UltimateCreditorId  | n/a           | n/a           |
| purposeCode                            | Purpose Code        | n/a           | n/a           |
| icelandicPurpose                       | IcelandicPurpose    | n/a           | n/a           |
| centralBankPurposeCode                 | CentralBankPurpose  | Mandatory     | Mandatory     |
| remittanceInformation<br>Structured    | Remittance          | n/a           | n/a           |
| remittanceInformation<br>UnStructured  | Max140Text          | Optional      | Optional      |
| requested<br>ExecutionDate             | ISODate             | Optional      | Optional      |
| requested<br>ExecutionTime             | ISODateTime         | n/a           | n/a           |

https://app.swaggerhub.com/apis/Openbanking.is/IcelandicBankB2B/1.0.0