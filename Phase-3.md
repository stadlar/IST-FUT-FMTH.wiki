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
| creditorName                           | Max70Text           | n/a           | n/a           |
| creditorAddress                        | Address             | n/a           | n/a           |
| ultimateCreditor                       | Max70Text           | Optional      | Optional      |
| ultimateCreditorId                     | UltimateCreditorId  | Optional      | Optional      |
| purposeCode                            | Purpose Code        | n/a           | n/a           |
| icelandicPurpose                       | IcelandicPurpose    | Optional      | Optional      |
| centralBankPurposeCode                 | CentralBankPurpose  | Mandatory     | Mandatory     |
| remittanceInformation<br>Structured    | Remittance          | Optional      | Optional      |
| remittanceInformation<br>UnStructured  | Max140Text          | Optional      | Optional      |
| requested<br>ExecutionDate             | ISODate             | Optional      | Optional      |
| requested<br>ExecutionTime             | ISODateTime         | n/a           | n/a           |
| partialPayment                         | Boolean             | n/a           | n/a           |

**partialPayment** describes the behavior when the payment product offers a partial payment for a claim. <br>
**icelandicPurpose** Text key to describe the purpose of the transaction <br>
https://app.swaggerhub.com/apis/Openbanking.is/IcelandicBankB2B/1.0.0