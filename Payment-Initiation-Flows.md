## Flows

The payment initiation flow depends heavily on the SCA approach implemented by the
ASPSP. The most complex flow is the flow for the Embedded SCA Approach, which further
differs on whether there are various authentication methods available for the PSU. In the
following, the different API flows are provided as an overview of these different scenarios.

## 1. Redirect SCA Approach: Explicit Start of the Authorisation Process

If the ASPSP supports the Redirect SCA Approach, the message flow within the payment
initiation service is simple. The Payment Initiation Request is followed by an explicit request
of the TPP to start the authorization. This is followed by a redirection to the ASPSP SCA
authorization site. A status request might be requested by the TPP after the session is redirected to the TPP’s system.

[01-Redirect-SCA-Approach-Explicit-Start-of-the-Authorisation-Process.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/01-Redirect-SCA-Approach-Explicit-Start-of-the-Authorisation-Process.PNG)

## 2. Redirect SCA Approach: Implicit Start of the Authorisation Process

ASPSPs might start the authorization process implicitly in case of no additional data is
needed from the TPP. This optimization process results in the following flow (which is exactly
the Redirect SCA Approach flow from version 1.0 and 1.1 of the Implementation
Guideline before authorization sub-resources have been established). In this case, the
redirection of the PSU browser session happens directly after the Payment Initiation
Response. In addition, an SCA status request can be sent by the TPP to follow the SCA
process (not shown in the diagram).

[02-Redirect-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/02-Redirect-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG)

## 3. OAuth2 SCA Approach: Implicit Start of the Authorisation Process

If the ASPSP supports the OAuth2 SCA Approach, the flow is very similar to the Redirect
SCA Approach with the implicit start of the Authorisation Process. Instead of redirecting the PSU
directly to an authentication server, the OAuth2 protocol is used for the transaction
authorization process.

[03-OAuth2-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/03-OAuth2-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG)

## 4. Decoupled SCA Approach: Implicit Start of the Authorisation Process

The transaction flow in the Decoupled SCA Approach is similar to the Redirect SCA
Approach. The difference is that the ASPSP is asking the PSU to authorize the payment e.g.
via a dedicated mobile app, or any other application or device which is independent of the
online banking frontend. The ASPSP is asking the TPP to inform the PSU about this
authentication by sending a corresponding PSU Message like "Please use your xxx App to
authorize the payment". 

[04-Decoupled-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/04-Decoupled-SCA-Approach-Implicit-Start-of-the-Authorisation-Process.PNG)

## 5. Embedded SCA Approach without SCA method

In the following, several exemplary flows are shown, where the ASPSP has chosen to
process the SCA methods through the PISP – ASPSP interface. In any case, the PSU
normally will need to authenticate himself with a first factor, before any account or SCA
method details will be available to the PISP. So even in the case where the Payment Initiation is
accepted without an SCA method due e.g. to an exemption list, the PSU is asked via the
PISP to provide the PSU Identification and e.g. a password or an OTP. The later exemplary
flows then will show scenarios, where complexities like SCA processing and choosing an
SCA method will be added. 

[05-Embedded-SCA-Approach-without-SCA-method.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/05-Embedded-SCA-Approach-without-SCA-method.PNG)

## 6. Embedded SCA Approach with only one SCA method available

In the case where only one SCA method is available, the "Authorise Transaction Request" is
added to the flow, where the TPP is transmitting the authentication data of the customer, e.g.
an OTP with included dynamic linking to the transaction details.

[06-Embedded-SCA-Approach-with-only-one-SCA-method-available.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/06-Embedded-SCA-Approach-with-only-one-SCA-method-available.PNG)

## 7. Embedded SCA Approach with Selection of an SCA method

In the following flow, there is a selection of an SCA method added in the case of the ASPSP
supporting several SCA methods for the corresponding PSU. The ASPSP transmits first the
available methods to the PISP. The PISP might filter them if not all authentication methods
can be technically supported. The available methods then are presented to the PSU for
choice.

[07-Embedded-SCA-Approach-with-Selection-of-an-SCA-method.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/07-Embedded-SCA-Approach-with-Selection-of-an-SCA-method.PNG)

# Combination of Flows due to mixed SCA Approaches

## 8. Multilevel SCA Approach: Example of the Redirect SCA Approach

The multilevel SCA Approach supports the authorization of payment by several users, e.g.
in a 4 eyes principle authorization. Multilevel SCA is always handled with the Explicit start of
the several Authorisation Mechanisms. In the following the flow for a 4 eyes principle
authorization is shown, where both SCA are performed by a redirect. 

[08-Multilevel-SCA-Approach-Example-for-the-Redirect-SCA-Approach.PNG](https://raw.githubusercontent.com/stadlar/IST-FUT-FMTH/master/Images/Flows/08-Multilevel-SCA-Approach-Example-for-the-Redirect-SCA-Approach.PNG)