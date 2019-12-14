# Elements

| Element  | Description |
| ------------- |-------------|
| endToEndIdentification | Max35Text         | 			
| debtorAccount	         | Account Reference | 			
| ultimateDebtor         | Max70Text         |  			
| instructedAmount       | Amount            |		
| creditorAccount        | Account Reference*|
| creditorAgent	         | BICFI             |
| creditorName	         | Max70Text         |
| creditorAddress	 | Address           |
| ultimateCreditor	 | Max70Text         |
| purposeCode	         | Purpose Code      |
| remittanceInformation Unstructured | 	Max140Text |
| remittanceInformation Structured   | 	Remittance |
| requestedExecutionDate	     | ISODate |
| requestedExecutionTime	     | ISODateTime |	

## balance 
| Element  | Description |
| ------------- |-------------|
| balanceAmount | Amount of the balance with currency |
| balanceType   | See bottom of page for Icelandic def |
| creditLimitIncluded | Is credit limit included in the balance amount |
| lastChangeDateTime  | Not used in Iceland |
| referenceDate | Reference date of the balance |
| lastCommittedTransaction | Not used in Iceland |



## accountDetails
| Element  | Description |
| ------------- |-------------|
| iban {or}     | iban number of the account |
| bban {or}     | the claim key only used in creditor |
| pan {or}      | id of the credit card only used in creditor |
| maskedPan     | masked pan of the credit card only used in creditor |
| currency      | currency of the card |

## transactionDetails
| Element  | Description |
| ------------- |-------------|
| transactionId     | unique identifier used in the GET Transcation Detail Request |
| entryReference    | The same identification as for example used within camt.05x messages. |
| endToEndId        | Unique end to end identity |
| mandateId         | Identification of Mandates, e.g. a SEPA Mandate ID. |
| checkId           | Identification of a Cheque. |
| creditorId        | Identification of Creditors, e.g. a SEPA Creditor ID. |
| bookingDate       | Transaction booking date |
| valueDate         | The Date at which assets become available to the account owner in case of a credit |
| transactionAmount | The amount of the transaction |
| currencyExchange  | Currency exchange |
| creditorName      | Name of the creditor, can be written in the form of SSN:Name |
| creditorAccount   | Creditor account, the visibility depends on the deposit/withdrawal and the owners of each account |
| ultimateCreditor  | Ultimate creditor |
| debtorName        | Name of the debtor, can be written in the form of SSN:Name |
| debtorAccount     | Debtor account, the visibility depends on the deposit/withdrawal and the owners of each account |
| ultimateDebtor    | Ultimate debtor |
| remittanceInformationUnstructured | Transaction description |
| remittanceInformationStructuredArray | Structured messages for the transaction |
| additionalInformation | Not used |
| purposeCode | Text key for the transaction|
|
```
        purposeCode:
          $ref: "#/components/schemas/purposeCode"
        bankTransactionCode:
          $ref: "#/components/schemas/bankTransactionCode"
        proprietaryBankTransactionCode:
          $ref: "#/components/schemas/proprietaryBankTransactionCode"
        _links:
          $ref: "#/components/schemas/_linksTransactionDetails"
```

## Account Reference*
```
    accountReference:
      description: | 
        Reference to an account by either
          * IBAN, of a payment accounts, or
          * BBAN, for payment accounts if there is no IBAN, or 
          * the Primary Account Number (PAN) of a card, can be tokenised by the ASPSP due to PCI DSS requirements, or
          * the Primary Account Number (PAN) of a card in a masked form, or
          * an alias to access a payment account via a registered mobile phone number (MSISDN).
      type: object
      properties:
        iban: 
          $ref: "#/components/schemas/iban"
        bban: 
          $ref: "#/components/schemas/bban"
        pan: 
          $ref: "#/components/schemas/pan"
        maskedPan: 
          $ref: "#/components/schemas/maskedPan"
        msisdn: 
          $ref: "#/components/schemas/msisdn"
        currency:
          $ref: "#/components/schemas/currencyCode"
``` 

| Attribute                | Type           | Condition    | Description                                                                                         |
|--------------------------|----------------|--------------|-----------------------------------------------------------------------------------------------------|
| iban                     | IBAN           | Conditional  |                                                                                                     |
| pan                      | Max35Text      | Conditional  | Primary Account Number (PAN) of a card, can be tokenised by the ASPSP due to PCI DSS requirements.  |
| maskedPan                | Max35Text      | Conditional  | Primary Account Number (PAN) of a card in a masked form.                                            |
| currency                 | Currency Code  | Optional     | ISO 4217 Alpha 3 currency code                                                                      |
| bban*                 | Max35Text      | Conditional  | This data element contains CLAIMKEY BBAN+Date in this form. bbbbsscccccciiiiiiiiix+yyyymmdd. <br>* b = National bank code<br>* i = ISK Kennitala<br>* s = Branch code<br>* c = Account number<br>* x = National check digit<br>* yyyy = Year<br>* mm = Month (01-12)<br>* dd = Day"                |
* only applicable to creditorAccount

## Describe attributes

| Attribute | Description |
| --------- | ----------- |
| transactionStatus | ACCP: Accepted with the technical validation<br>ACSP: Accepted by the clearing system<br>ACWC: Accepted with a change<br>PDNG: Pending Payment<br>RCVD: Received<br>RJCT: Rejected |
| account-id | GUID pointing to IBAN| 
| executionRule | **following**: If execute date is bank holiday or weekend then execute on next day<br> **preceding**: If execute date is bank holiday or weekend then execute on previous day |
| frequency | The following values are available: "Daily", "Weekly", "EveryTwoWeeks", "Monthly", "EveryTwoMonths", "Quarterly", "SemiAnnual", "Annual" |

## remittanceInformationUnstructuredArray
| Code | Description |
| ---- | ----------- |
| short | Text is visible to both payment sender and payment receiver |
| ref   | Text is visible to both payment sender and payment receiver and contains reference |
| desc  | Text is only visible to the sender and contains longer description |

## balanceType
| Code | Description (Icelandic) |
| ---- | ----------- |
| closingBooked | Dagslokastaða |
| expected      | Á leiðinni (ekki staða) |
| authorised    | Til ráðstöfunar |
| interimAvailable | Til ráðstöfunar svæðið "creditLimitIncluded" sem sett sem true |
| interimBooked | Staða án heimildar |
| forwardAvailable | Staða miðað við “reference date” |
