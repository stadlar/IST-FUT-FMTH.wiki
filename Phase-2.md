# Introduction 
This workshop agreement (WA) is written to present a preferred way to implement payments and accounts according to the European initiative Berlin Group for implementing PSD2 in Icelandic finance and banking transactions.

One part of the WA is the confirmation of will to participate in the Berlin Group initiative and to recommend a common domestic platform for distributing and maintaining the products.

API interfaces enable accounting systems, payment systems, information systems and other systems to exchange data with the banks without registering in traditional online banking. An example of exchanging data with the banks can be through the accounting systems interface. With a click of a button in the accounting system exchange of data is performed by the system in background and latest statement for your accounts is shown in the accounting system.

The Icelandic banks together with RB (Clearing House of Iceland), Central Bank of Iceland, software companies, billing companies, fintech companies and other stakeholders within the TN FMÞ at the Icelandic Standards Council have written a standard on how the banks should conduct electronic interconnection in the construction of interfaces APIs. The first version of that standard was published in 2007 and was named IOBWS (Icelandic Online Banking Web Service). Six years later, version 2, IOBWS 2.0 of the standard was published. The work was developed to make corrections and upgrade to business operations that were not foreseen in the earlier standard. This document describes the results of the first phase of the third IOBWS project, IOBWS 3.0.

Next phases of the IOBWS 3.0 project will provide technical specifications of the of remaining domestic open banking platform.

This document is based on the results from two working groups of the TN-FMÞ, VH-1 Financial claims and VH-2 Technical claims, presented on the ÍST workshop VS-3 Innlendar greiðslur og innlán on the 12-12-2019. The following workshop agree¬ment describes national modifications to Berlin-group NextGenPSD2 technical specifications and needed recommendation for national implementation. 
The purpose is to fully support Payment Service Directive 2 (PSD2) by a domestic open banking platform and thereby enable stakeholders to trust the Icelandic environment.

## Scope 
The Icelandic banks joint effort to create third version of the IOBWS (Icelandic Online Banking Web Service) is described in this workshop agreement. The third version of IOBWS will support the domestic implementation of the Payment Service Directive (EU 2015/2366, also known as PSD2). 

The workshop agreed to extend the Berlin Group NextGenPSD2 Framework and add Icelandic requirements to the frame¬work. Berlin Group NextGenPSD2 includes payments, accounts and consent. NextGenPSD2 can be described as 'Access to Account (XS2A) Framework' with data model (at conceptual, logical and physical data levels) and associated messaging. 

The workshop agreed to define three payment products and to make changes to the data model to include claim payments.
This document reflects the agreements made on the workshop ÍST VS-3 Innlendar greiðslur og innlán, and are based on the analysis of two working groups of TN-FMÞ on the matter. 


Phase 2
Approved changes:
1. New attribute "partialPayment: Boolean" added to Payment Product only applicable to Claim Payments.
2. For account reference, bban is used to store the claim key.
3. The accountDetails object contains "creditLimit".
4. In the remittanceInformationStructured is used for my description.
5. Only support JSON messages.
6. The attribute “endToEndIdentification” is used for the short description.
7. The attribute " icelandicPurpose" is used for the text key (is. textalykill) and the text key description. 
8. The attribute "ultimateDebtorId" and "ultimateCreditorId" can be used as referenced person example "0101714569".
9. The attribute "remittanceInformationStructured" is used as follows 9.1 "referenceissuer": "RF67123456780" used for reference (is. tilvísun) 9.2 "reference": "RF67123456780" used for bill number (is. seðilnúmer 7 stafir).
10. The attribute "remittanceInformationUnstructured" is used for payment description visible for both parties (is. skýring greiðslu).
11. The attribute "remittanceInformationUnStructuredArray contains payment definition (is. skýring greiðanda).
12. If a company has n-eyes payment confirmation process, then payment instruction is not done until all required people have confirmed the payment instruction.
13. Payment records in bulk payments shall include “resourceId” that identifies the record.
14. Payment initiation returns always on paymentId even for bulk payments or periodic payments.


