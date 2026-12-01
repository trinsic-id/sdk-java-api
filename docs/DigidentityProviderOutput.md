

# DigidentityProviderOutput

Identity output for the digidentity provider.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**sub** | **String** | Subject identifier returned by Digidentity. |  [optional] |
|**preferredUsername** | **String** | Preferred username returned by Digidentity. |  [optional] |
|**email** | **String** | Email address returned by Digidentity. |  [optional] |
|**emailVerified** | **Boolean** | Whether Digidentity verified the email address, when reported. |  [optional] |
|**phoneNumberVerified** | **Boolean** | Whether Digidentity verified the phone number, when reported. |  [optional] |
|**givenName** | **String** | Given name returned by Digidentity. |  [optional] |
|**middleName** | **String** | Middle name returned by Digidentity. |  [optional] |
|**familyName** | **String** | Family name returned by Digidentity. |  [optional] |
|**birthDate** | **LocalDate** | Date of birth in YYYY-MM-DD format. |  [optional] |
|**gender** | **String** | Gender returned by Digidentity. |  [optional] |
|**phoneNumber** | **String** | Phone number returned by Digidentity. |  [optional] |
|**address** | [**DigidentityAddressOutput**](DigidentityAddressOutput.md) | Registered address returned by Digidentity. |  [optional] |



