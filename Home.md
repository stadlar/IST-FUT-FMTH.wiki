# Staðlaráð Íslands | https://www.stadlar.is/ | VSS 310 Greiðslur og innlán

## Phase 2

Approved changes:
1. New attribute "partialPayment: Boolean" added to Payment Product only applicable to Claim Payments.
2. For account reference, bban is used to store the claim key
3. The accountDetails object contains "creditLimit"
4. In the remittanceInformationStructured the following codes are supported "short", "long", "ref", "desc"
5.  balanceType are defined as follows:
    1. **closingBooked**: EOF, end of day.
    2. **expected**: Arriving (not status)
    3. **authorised**: Available
    4. **interimAvailable**: At your disposal when "creditLimitIncluded" is True
    5. **interimBooked**: Without credit limit.
    6. **forwardAvailable**: Status at reference date
6. Only support JSON messages
7. The attribute "purposeCode" is used as text key (IS. texta lykill)
8. The attribute "ultimateDebtor" can be used as referenced person example "0101714569",                                     
9. The attribute "remittanceInformationStructured" is used as follows 
   9.1 "referenceissuer": "RF67123456780" used for reference (is. Tilvísun)
   9.2 "reference": "RF67123456780" used for bill numer (is. Seðilnúmer 7 stafir)
10. The attribute "remittanceInformationUnstructured" is used for payment description visible for both parties (is. Skýring greiðslu)
11. The attribute "remittanceInformationUnStructuredArray contains payment definition (is. Skýring greiðanda)
12. If a company has n-eyes payment confirmation process then payment instruction is not done until all required people have confirmed the payment instruction.

### Definition of elements
The following elements are used to define the payment product. It is important to understand the meaning of each element to see how it fits in the big picture:
* **endToEndIdentification** (Max35Text): This element is mandatory and provided by the API consumer to track requests. If API request is successful then paymentId is returned to be used to lookup payment instruction, cancel payment instruction. The is one important notice: Is payment has been performed then cancelling is impossible. 
* **debtorAccount** (Account Reference): Debtor account is the account used to transfer money from.
* **debtorId** (Max35Text): Can be used to define id of the debtor.
* **ultimateDebtor** (Max70Text): Ultimate Debtor identifies the party that owes the cash to the Creditor as a result of receipt of goods or services. 
* **instructedAmount** (Amount): Amount and currency to be transferred. 
* **creditorAccount** (Account Reference): Creditor account is the account used to transfer money to.
* **creditorId** (Max35Text): Can be used to define id of the creditor.
* **creditorName** (Max70Text): Not used.
* **creditorAddress** (Address): Not used.
* **ultimateCreditor** (Max70Text): Not used.
* **purposeCode** (Purpose Code): Text key (is. Texta lykill)
* **remittanceInformationUnStructured** (Max140Text): See approved changes.
* **ExecutionDate** (ISODate): Execution date if not today, if used then set as future date.
* **ExecutionTime** (ISODateTime): Will be supported in the future.
* **partialPayment** (Boolean): Only used when a claim is paid by transferring amount from debtorAccount to existing claim. If claim allows partial payment and API consumer want to pay for example ISK 500 of ISK 1000 claim then this flag is used. 
