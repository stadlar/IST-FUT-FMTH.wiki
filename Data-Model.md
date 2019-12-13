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
```
    balance:
      description: |
        A single balance element
      type:
        object
      required:
        - balanceAmount
        - balanceType
      properties:
        balanceAmount:
          $ref: "#/components/schemas/amount"
        balanceType:
          $ref: "#/components/schemas/balanceType"
        creditLimitIncluded:
          description: |
            A flag indicating if the credit limit of the corresponding account 
            is included in the calculation of the balance, where applicable.
          type: boolean
          example: false
        lastChangeDateTime:
          description: |
            This data element might be used to indicate e.g. with the expected or booked balance that no action is known 
            on the account, which is not yet booked.
          type: string
          format: date-time
        referenceDate:
          description: Reference date of the balance
          type: string
          format: date
        lastCommittedTransaction:
          description: |
            "entryReference" of the last commited transaction to support the TPP in identifying whether all 
            PSU transactions are already known.
          type: string
          maxLength: 35
```


## accountDetails
```
    accountDetails:
      description: |
        The ASPSP shall give at least one of the account reference identifiers:
          - iban
          - bban
          - pan
          - maskedPan
          - msisdn
        If the account is a multicurrency account currency code in "currency" is set to "XXX".
      type: object
      required:
        - currency
      properties:
        resourceId:
          description: This shall be filled, if addressable resource are created by the ASPSP on the /accounts or /card-accounts endpoint.
          type: string
        iban:
          $ref: "#/components/schemas/iban"
        bban:
          $ref: "#/components/schemas/bban"
        msisdn:
          $ref: "#/components/schemas/msisdn"
        currency:
          $ref: "#/components/schemas/currencyCode"
        name:
          description: Name of the account given by the bank or the PSU in online-banking.
          type: string
          maxLength: 35
        product:
          description: Product name of the bank for this account, proprietary definition.
          type: string
          maxLength: 35
        cashAccountType:
          $ref: "#/components/schemas/cashAccountType"
        status:
          $ref: "#/components/schemas/accountStatus"
        bic:
          $ref: "#/components/schemas/bicfi"
        linkedAccounts:
          description: Case of a set of pending card transactions, the APSP will provide the relevant cash account the card is set up on.
          type: string
          maxLength: 70
        usage:
          description: |
            Specifies the usage of the account
              * PRIV: private personal account
              * ORGA: professional account
          type: string
          maxLength: 4
          enum:
            - "PRIV"
            - "ORGA"
        details:
          description: |
            Specifications that might be provided by the ASPSP
              - characteristics of the account
              - characteristics of the relevant card
          type: string
          maxLength: 140
        balances:
          $ref: "#/components/schemas/balanceList"
        _links:
          $ref: "#/components/schemas/_linksAccountDetails"
```

## balanceType
```
    balanceType:
      type: string
      enum:
          - "closingBooked"
          - "expected"
          - "authorised"
          - "openingBooked"
          - "interimAvailable"
          - "interimBooked"
          - "forwardAvailable"
          - "nonInvoiced"
```

## transactionDetails
```
    transactionDetails:
      description: Transaction details
      type: object
      required:
        - transactionAmount
      properties:
        transactionId:
          description: |
            the Transaction Id can be used as access-ID in the API, where more details on an transaction is offered. 
            If this data attribute is provided this shows that the AIS can get access on more details about this 
            transaction using the GET Transaction Details Request 
          type: string
        entryReference:
          description: |
            Is the identification of the transaction as used e.g. for reference for deltafunction on application level. 
            The same identification as for example used within camt.05x messages.
          type: string
          maxLength: 35
        endToEndId:
          description: Unique end to end identity.
          type: string
          maxLength: 35
        mandateId:
          description: Identification of Mandates, e.g. a SEPA Mandate ID.
          type: string
          maxLength: 35
        checkId:
          description: Identification of a Cheque.
          type: string
          maxLength: 35
        creditorId:
          description: Identification of Creditors, e.g. a SEPA Creditor ID.
          type: string
          maxLength: 35
        bookingDate:
          $ref: "#/components/schemas/bookingDate"
        valueDate:
          description: The Date at which assets become available to the account owner in case of a credit.
          type: string
          format: date
        transactionAmount:
          $ref: "#/components/schemas/amount"
        currencyExchange:
          $ref: "#/components/schemas/reportExchangeRateList"
        creditorName:
          $ref: "#/components/schemas/creditorName"
        creditorAccount:
          $ref: "#/components/schemas/accountReference"
        ultimateCreditor:
          $ref: "#/components/schemas/ultimateCreditor"
        debtorName:
          $ref: "#/components/schemas/debtorName"
        debtorAccount:
          $ref: "#/components/schemas/accountReference"
        ultimateDebtor:
          $ref: "#/components/schemas/ultimateDebtor"
        remittanceInformationUnstructured: 
          $ref: "#/components/schemas/remittanceInformationUnstructured"
        remittanceInformationStructured:
          description: |
            Reference as contained in the structured remittance reference structure (without the surrounding XML structure).
            
            Different from other places the content is containt in plain form not in form of a structered field.
          type: string
          maxLength: 140
        additionalInformation:
          description: |
            Might be used by the ASPSP to transport additional transaction related information to the PSU.
          type: string
          maxLength: 512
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
