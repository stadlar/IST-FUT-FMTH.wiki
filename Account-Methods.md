## Account Overview Methods

### [[Consent Request on Dedicated Accounts|Account-Definitions-Consent-Request-on-Dedicated-Accounts]]
Creates an account information consent resource at the ASPSP regarding access to accounts specified in this request

### [[Consent Request on Account List or without Indication of Accounts|Account-Definitions-Consent Request on Account List or without Indication of Accounts]]
This function is supported by the same call as the Consent Request on Dedicated Accounts. The only difference is that the call only contains the "availableAccounts" or “availableAccountsWithBalances” sub attribute within the "access" attribute with value "allAccounts".<br><br>
In this case the call creates an account information consent resource at the ASPSP to return a list of all available accounts, resp. all available accounts with its balances. For the first of these specific Consent Requests, no assumptions are made for the SCA Approach by this specification, since there are no balances or transaction information contained and this is then not unambigously required by [EBA-RTS]. It is up to the ASPSP to implement the appropriate requirements on customer authentication.

### [[Get Status Request|Account-Definitions-Get-Status-Request]]
Can check the status of an account information consent resource

### [[Get Consent Request|Account-Definitions-Get-Consent-Request]]
Returns the content of an account information consent object. This is returning the data for the TPP especially in cases, where the consent was directly managed between ASPSP and PSU e.g. in a re-direct SCA Approach.

### [[Delete an Account Information Consent Object|Account-Definitions-Delete an Account Information-Consent-Object]]
The TPP can delete an account information consent object if needed

### [[Read Account List|Account-Definitions-Read-Account-List]]
Reads a list of bank accounts, with balances where required. It is assumed that a consent of the PSU to this access is already given and stored on the ASPSP system. The addressed list of accounts depends then on the PSU ID and the stored consent addressed by consentId, respectively the OAuth2 access token.

### [[Read Account Details|Account-Definitions-Read-Account-Details]]
Reads details about an account, with balances where required. It is assumed that a consent of the PSU to this access is already given and stored on the ASPSP system. The addressed details of this account depends then on the stored consent addressed by consentId, respectively the OAuth2 access token.

### [[Read Balance|Account-Definitions-Read-Balance]]
Reads account data from a given account addressed by "account-id".

### [[Read Transaction List|Account-Definitions-Read-Transaction-List]]
Reads account data from a given account addressed by "account-id".

### [[Read Transaction Details|Account-Definitions-Read-Transaction-Details]]
Reads transaction details from a given transaction addressed by “transactionId” on a given account addressed by "account-id". This call is only available on transactions as reported in a JSON format.

## Phase 3

### Read Card Account List
Reads a list of card accounts with additional information, e.g. balance information. It is assumed that a consent of the PSU to this access is already given and stored on the ASPSP system. The addressed list of card accounts depends then on the PSU ID and the stored consent addressed by consentId, respectively the OAuth2 access token.

### Read Card Account Details
Reads details about a card account. It is assumed that a consent of the PSU to this access is already given and stored on the ASPSP system. The addressed details of this account depends then on the stored consent addressed by consentId, respectively the OAuth2 access token.

### Read Card Account Balance
Reads balance data from a given card account addressed by "account-id".

### Read Card Account Transaction List
Reads account data from a given card account addressed by "account-id".

