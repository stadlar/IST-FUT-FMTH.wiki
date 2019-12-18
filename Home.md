# Staðlaráð Íslands | https://www.stadlar.is/ | VSS 310 Greiðslur og innlán

## Phase 2

Approved changes:
1. New attribute "partialPayment: Boolean" added to Payment Product only applicable to Claim Payments.
2. New attribute "remittanceInformationStructuredArray" added to Payment Product
3. For account reference, bban is used to store the claim key
4. The accountDetails object contains "creditLimit"
5. In the remittanceInformationStructuredArray the following codes are supported "short", "long", "ref", "desc"
6.  balanceType are defined as follows:
    1. **closingBooked**: Dagslokastaða
    2. **expected**: Á leiðinni (ekki staða)
    3. **authorised**: Til ráðstöfunar
    4. **interimAvailable**: Til ráðstöfunar svæðið "creditLimitIncluded" sem sett sem true
    5. **interimBooked**: Staða án heimildar
    6. **forwardAvailable**: Staða miðað við “reference date”
7. Only support JSON messages

### [[Payment Definitions|Payment-Definitions]]
  * [[Initiation Flows|Payment-Initiation-Flows]]
  * [[Methods|Payment-Definitions-Methods]]
    * [[Payment Initiation|Payment-Definitions-Payment-Initiation]]
    * [[Transaction Status|Payment-Definitions-Transaction-Status]]
    * [[Get Payment|Payment-Definitions-Get-Payment]]
    * [[Cancellation|Payment-Definitions-Payment-Cancellation]]
    * [[Cancellation Authorisation|Payment-Definitions-Cancellation Authorisation Sub-Resources]]
  * [[Payment Service|Payment-Service]]
  * [[Payment Product|Payment-Product]]
    * [[Bulk Payments|Payment-Product-bulk-payments]]
    * [[Periodic Payments|Payment-Product-periodic-payments]]
  * [[Request Header|Payment-Request-Header]]
  * [[Response Header|Payment-Response-Header]]
### [[Confirmation of funds|Confirmation-of-funds-Definitions]]
  * [[Methods|Confirmation-Methods]]
    * [[Confirmation of Funds Consent|Confirmation-of-Funds-Consent-Request]]
    * [[Get Status Request|Get-Status-Request]]
    * [[Get Consent Request|Get-Consent-Request]]
    * [[Revoke a Confirmation of Funds Consent|Revoke-a-Confirmation-of-Funds-Consent]]
### [[Account Overview Definitions|Account-Overview-Definitions]]
  * [[Responses|Account-Responses]]
  * [[Methods|Account-Methods]]
    * [[Consent Request (single)|Account-Definitions-Consent-Request-on-Dedicated-Accounts]]
    * [[Consent Request (list)|Account-Definitions-Consent Request on Account]]
    * [[Get Status|Account-Definitions-Get-Status-Request]]
    * [[Get Consent|Account-Definitions-Get-Consent-Request]]
    * [[Delete Consent|Account-Definitions-Delete an Account Information-Consent-Object]]
    * [[Read Accounts|Account-Definitions-Read-Account-List]]
    * [[Read Account|Account-Definitions-Read-Account-Details]]
    * [[Read Balance|Account-Definitions-Read-Balance]]
    * [[Read Transactions|Account-Definitions-Read-Transaction-List]]
    * [[Read Transaction|Account-Definitions-Read-Transaction-Details]]
    * *Phase 3*
    * Read Card Account List
    * Read Card Account Details
    * Read Card Account Balance
    * Read Card Account Transaction List
  * [[Account Header|Account-Request-Header]]
### [[Responses|Responses]]
### [[Scenarios|Scenarios]]
### [[Changes to the data model|Data-Model]]




