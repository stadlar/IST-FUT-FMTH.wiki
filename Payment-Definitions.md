## Iceland - Payment Products

| Data Element  | Type          | Icelandic Domestic - Credit Transfer | Icelandic Domestic - Claim Payment | Icelandic Domestic - Credit Card Deposit   |  |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| endToEndIdentification                 | Max35Text           | Optional      | Optional      | Optional      |  |
| debtorAccount                          | Account Reference   | Mandatory     | Mandatory     | Mandatory     |  |
| debtorId                               | Max35Text           | Optional      | Optional      | Optional      |  |
| ultimateDebtor                         | Max70Text           | Optional      | Optional      | Optional      |  |
| ultimateDebtorId                       | UltimateDebtorId    | Optional      | Optional      | Optional      |  |
| instructedAmount                       | Amount              | Mandatory     | Mandatory     | Mandatory     |  |
| creditorAccount                        | Account Reference   | Mandatory     | Mandatory     | Mandatory     |  |
| creditorId                             | Max35Text           | Optional      | Optional      | Optional      |  |
| creditorName                           | Max70Text           | n/a           | n/a           | n/a           |  |
| creditorAddress                        | Address             | n/a           | n/a           | n/a           |  |
| ultimateCreditor                       | Max70Text           | Optional      | Optional      | Optional      |  |
| ultimateCreditorId                     | UltimateCreditorId  | Optional      | Optional      | Optional      |  |
| purposeCode                            | Purpose Code        | n/a           | n/a           | n/a           |  |
| icelandicPurpose                       | IcelandicPurpose    | Optional      | Optional      | Optional      |  |
| remittanceInformation<br>Structured    | Remittance          | Optional      | Optional      | Optional      |  |
| remittanceInformation<br>UnStructured  | Max140Text          | Optional      | Optional      | Optional      |  |
| requested<br>ExecutionDate             | ISODate             | Optional      | Optional      | Optional      |  |
| requested<br>ExecutionTime             | ISODateTime         | n/a           | n/a           | n/a           |  |
| partialPayment                         | Boolean             | n/a           | Mandatory     | n/a           |  |

**partialPayment** describes the behavior when the payment product offers a partial payment for a claim. <br>
**icelandicPurpose** Text key to describe the purpose of the transaction <br>
https://app.swaggerhub.com/apis/Openbanking.is/IcelandicBankB2B/1.0.0