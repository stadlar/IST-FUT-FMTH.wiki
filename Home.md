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

