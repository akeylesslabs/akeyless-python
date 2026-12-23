# UpdateClassicKeyCertificate

UpdateClassicKeyCertificate is a command that updates the certificate for a classic key [Deprecated: Use clm update certificate --signer-key-name command]
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cert_file_data** | **str** | PEM Certificate in a Base64 format. Used for updating RSA keys&#39; certificates. | [optional] 
**certificate_format** | **str** |  | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | ClassicKey name | 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


