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

## Account Reference*
The Account Reference 

| Attribute                | Type           | Condition    | Description                                                                                         |
|--------------------------|----------------|--------------|-----------------------------------------------------------------------------------------------------|
| iban                     | IBAN           | Conditional  |                                                                                                     |
| pan                      | Max35Text      | Conditional  | Primary Account Number (PAN) of a card, can be tokenised by the ASPSP due to PCI DSS requirements.  |
| maskedPan                | Max35Text      | Conditional  | Primary Account Number (PAN) of a card in a masked form.                                            |
| msisdn                   | Max35Text      | Conditional  | An alias to access a payment account via a registered mobile phone number.                          |
| currency                 | Currency Code  | Optional     | ISO 4217 Alpha 3 currency code                                                                      |
| bban*                 | Max35Text      | Conditional  | This data element contains CLAIMKEY IBAN+Date in this form. ISKKbbbbsscccccciiiiiiiiix+yyyymmdd. <br>* b = National bank code<br>* s = Branch code<br>* c = Account number<br>* x = National check digit<br>* yyyy = Year<br>* mm = Month (01-12)<br>* dd = Day"                |
* only applicable to creditorAccount

## Describe attributes

* account-id: GUID pointing to IBAN
| Attribute | Description |
| --------- | ----------- |
| transactionStatus |   * ACCP: Accepted with the technical validation
  * ACSP: Accepted by the clearing system
  * ACWC: Accepted with a change
  * PDNG: Pending Payment
  * RCVD: Received
  * RJCT: Rejected |