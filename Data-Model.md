# accountDetails


| Field             | Rule  | Description                                               |
| ----------------- | ----- | --------------------------------------------------------- |
| resourceId        | M     | The account number                                        |
| iban              | M     | The IBAN account number                                   |
| bban              | O     | The BBAN account number                                   |
| msisdn            | NA    | Not used                                                  |
| currency          | M     | ISO 4217 Alpha 3 currency code                            |
| name              | O     | Name of the account                                       |
| product           | O     | Product name of the bank for this account                 |
| cashAccountType   | NA    | Not used                                                  |
| status            | M     | enabled, deleted, blocked                                 |
| bic               | O     | BICFI                                                     |
| linkedAccounts    | NA    | Not used                                                  |  
| usage             | NA    | Not used                                                  |
| details           | O     | Specifications that might be provided by the ASPSP        |
| creditLimit       | O     | Over draft limit rule on the account, in positive numbers |
| balances          | O     | A list of balances regarding this account                 |
| _links            | M     | Links to resources                                        |

Field rules
* M = Mandatory
* O = Optional
* C = Conditional
* NA = Not applicable / Not used
* IS = Icelandic 

### Query params
1. /v1/accounts:
    * (+) withCreditLimit (Query): Boolean
      If contained, this function reads the list of accessible payment accounts including the booking balance, 
      if granted by the PSU in the related consent and available by the ASPSP. This parameter might be ignored 
      by the ASPSP.
2. /v1/accounts/{account-id}:
    * (+) withCreditLimit (Query): Boolean
      If contained, this function reads the list of accessible payment accounts including the booking balance, 
      if granted by the PSU in the related consent and available by the ASPSP. This parameter might be ignored 
      by the ASPSP.

### Special cases

1. 

### Glossary
* Overdraft vs. CreditLimit
    * Credit limit is the amount of credit extended to the customer. Overdue balance 
      is the amount of money owned by the customer that has gone over it's due date. The due date is calculated 
      at posting by using the due date calculation field from the associated payment terms.


# balance


| Field                     | Rule  | Description                                               |
| ------------------------- | ----- | --------------------------------------------------------- |
| balanceAmount             | M     | Amount and currency                                       |
| balanceType               | M     | See 'Special cases'                                       |
| creditLimitIncluded       | O     | Is credit limit of the corresponding account is included  |
| lastChangeDateTime        | O     | ??                                                        |
| referenceDate             | M     | Reference date of the balance                             |
| lastCommittedTransaction  | O     | Name of the account                                       |

Field rules
* M = Mandatory
* O = Optional
* C = Conditional
* NA = Not applicable / Not used
* IS = Icelandic 

### Special cases

BalanceType:
* closingBooked
    * EOD, end of day
    * Balance of the account at the end of the pre-agreed account reporting period. It is the sum of the opening 
      booked balance at the beginning of the period and all entries booked to the account during the pre-agreed
      account reporting period.
* expected
    * Arriving
    * Balance composed of booked entries and pending items known at the time of calculation, which projects the
      end of day balance if everything is booked on the account and no other entry is posted.
* openingBooked
    * Same as last day closingBooked
    * Book balance of the account at the beginning of the account reporting period. It always equals the closing
      book balance from the previous report.
* interimAvailable
    * At your disposal when "creditLimitIncluded" is True
    * Available balance calculated in the course of the account ?servicer?s business day, at the time specified, 
      and subject to further changes during the business day. The interim balance is calculated on the basis of 
      booked credit and debit items during the calculation time/period specified.
* interimBooked
    * Without credit limit
    * Balance calculated in the course of the account service business day, at the time specified, and subject 
      to further changes during the business day. The interim balance is calculated on the basis of booked credit 
      and debit items during the calculation time/period specified.
* forwardAvailable
    * Status at reference date
    * Forward available balance of money that is at the disposal of the account owner on the date specified.
* nonInvoiced
    * Only for card accounts, to be checked yet.

# icelandicPurpose


| Field                     | Rule  | Description                                               |
| ------------------------- | ----- | --------------------------------------------------------- |
| code                      | M     | Text key                                                  |
| description               | O     | Description                                               |


Field rules
* M = Mandatory
* O = Optional
* C = Conditional
* NA = Not applicable / Not used
* IS = Icelandic 

### Special cases

# transactionDetails

| Field                             | Rule  | Description                                               |
| --------------------------------- | ----- | --------------------------------------------------------- |
| transactionId	                    | M     | Unique identifier for this record                         |
| transactionTimestamp              | M,IS  | Execution datetime of the record                          |
| entryReference                    | M     | Payment Correlation ID                                    |
| endToEndId                        | O     | Short description                                         |
| mandateId                         | O     | Identification of Mandates                                |
| checkId                           | NA    | Not used                                                  |
| creditorId                        | O     | Creditor id                                               |
| bookingDate                       | O     | The Date when an entry is booked                          |
| valueDate                         | M     | The Date at which assets become available                 |
| transactionAmount                 | M     | Amount and currency of this record                        |
| currencyExchange                  | C     | List. If transaction caused by any foreign exchange       |
| creditorName                      | O     | Creditor name                                             |
| creditorAccount                   | O     | Creditor account                                          |
| creditorAgent                     | O     | BICFI                                                     |
| ultimateCreditor                  | O     | Ultimate creditor                                         |
| ultimateCreditorId                | O,IS  | Ultimate creditor id                                      |
| debtorId                          | O,IS  | Debtor name                                               |
| debtorName                        | O     | Debtor name                                               |
| debtorAccount                     | O     | Debtor account                                            |
| debtorAgent                       | O     | BICFI                                                     |
| ultimateDebtor                    | O     | Ultimate debtor                                           |
| ultimateDebtorId                  | O,IS  | Ultimate debtor Id                                        |
| remittanceInformationUnstructured | O     | My description                                            |
| remittanceInformationStructured   | O     | Reference field 16 characters                             |
| additionalInformation             | O     | Additional transaction related information                |
| purposeCode                       | NA    | Not used                                                  |
| icelandicPurpose                  | O,IS  | Text code used as simple transaction categorization       |
| bankTransactionCode               | NA    | Not used                                                  |
| proprietaryBankTransactionCode    | NA    | Not used                                                  |
| balanceAfterTransaction           | O     | Balance after the transaction has been performed          |
| _links                            | O     | Link to transaction details                               |

Field rules
* M = Mandatory
* O = Optional
* C = Conditional
* NA = Not applicable / Not used
* IS = Icelandic 

### Special cases

1. In the case when source currency or destination currency is not 'ISK' then the transaction will contain
exchange rates.
    * Exchange rate from source currency to destination currency
    * Exchange rate from foreign currency to Icelandic krona
2. balanceAfterTransaction is not used for pending transactions
    
Example 1000 ISK to 6.5 EUR
```json
[{
  "sourceCurrency": "ISK",
  "exchangeRate": "152.0731",
  "unitCurrency": "ISK",
  "targetCurrency": "EUR",
  "quotationDate": "2020-06-09",
  "contractIdentification": "Financial Gain Tax Rate"
}]
```

Example 7.5 USD to 6 EUR
```json
[{
  "sourceCurrency": "ISK",
  "exchangeRate": "132.28",
  "unitCurrency": "ISK",
  "targetCurrency": "USD",
  "quotationDate": "2020-06-09",
  "contractIdentification": "Financial Gain Tax Rate"
},{
  "sourceCurrency": "USD",
  "exchangeRate": "1.1274",
  "unitCurrency": "USD",
  "targetCurrency": "EUR",
  "quotationDate": "2020-06-09",
  "contractIdentification": ""
}]
```

    