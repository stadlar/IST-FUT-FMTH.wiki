## Iceland - Payment Products

Only JSON is supported

| Data Element  | Type          | Icelandic Domestic - Credit Transfer | Icelandic Domestic - Claim Payment | Icelandic Domestic - Credit Card Deposit   |  |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| endToEndIdentification                 | Max35Text           | Mandatory     | Mandatory     | Mandatory     |  |
| debtorAccount                          | Account Reference   | Mandatory     | Mandatory     | Mandatory     |  |
| debtorId                               | Max35Text           | Optional      | Optional      | Optional      |  |
| ultimateDebtor                         | Max70Text           | Optional      | Optional      | Optional      |  |
| instructedAmount                       | Amount              | Mandatory     | Mandatory     | Mandatory     |  |
| creditorAccount                        | Account Reference   | Mandatory     | Mandatory     | Mandatory     |  |
| creditorId                             | Max35Text           | Optional      | Optional      | Optional      |  |
| creditorName                           | Max70Text           | n.a.          | n.a.          | n.a.          |  |
| creditorAddress                        | Address             | n.a.          | n.a.          | n.a.          |  |
| ultimateCreditor                       | Max70Text           | Optional      | Optional      | Optional      |  |
| purposeCode                            | Purpose Code        | Optional      | n.a.          | n.a.          |  |
| remittanceInformation<br>StructuredArray | Array of Remittance | Optional      | Optional      | Optional      |  |
| remittanceInformation<br>UnStructured      | Max140Text          | Optional      | n.a.          | Optional      |  |
| requested<br>ExecutionDate                 | ISODate             | Optional      | Optional      | Optional      |  |
| requested<br>ExecutionTime                 | ISODateTime         | n.a.          | n.a.          | n.a.          |  |
| partialPayment                         | Boolean             | n.a.          | Mandatory     | n.a.          |  |

**partialPayment** describes the behavior when the payment product offers a partial payment for a claim. 