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

