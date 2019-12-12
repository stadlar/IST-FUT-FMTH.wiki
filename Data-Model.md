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

## (4862 balance) 
.. Bæta við lýsingu

## (4493 accountDetails)
.. Bæta við lýsingu

## (4354 balanceType)
.. Bæta við lýsingu

## (4688 transactionDetails)
.. Bæta við lýsingu

## Account Reference*
The Account Reference 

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
