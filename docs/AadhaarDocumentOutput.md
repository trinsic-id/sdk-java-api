

# AadhaarDocumentOutput

The identity details extracted from an Aadhaar document.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**aadhaarNumberLastFour** | **String** | The last four digits of the Aadhaar number on the document. |  [optional] |
|**name** | **String** | The full name on the Aadhaar document. |  [optional] |
|**dateOfBirth** | **LocalDate** | The date of birth on the Aadhaar document, in YYYY-MM-DD format. |  [optional] |
|**gender** | **String** | The gender value on the Aadhaar document. |  [optional] |
|**address** | [**AadhaarAddress**](AadhaarAddress.md) | The address on the Aadhaar document. |  [optional] |
|**fullAddress** | **String** | The complete address returned with the Aadhaar details. |  [optional] |



