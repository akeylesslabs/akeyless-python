# ClmKeyGenFlags

ClmKeyGenFlags is an exported alias: the flag parser can only fill the fields of an embedded struct whose field name is exported.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** | The algorithm to use for generating the new key | [optional] [default to 'RSA4096']
**cert_data_base64** | **str** | The CA certificate to import (PEM), base64 encoded | [optional] 
**_import** | **bool** | Import a key and a certificate instead of generating them | [optional] 
**key_data_base64** | **str** | The RSA private key to import (PEM or OpenSSH), base64 encoded | [optional] 
**key_type** | **str** | The type of the key to generate (dfc/classic-key) | [optional] [default to 'dfc']
**protection_key_name** | **str** | The name of a key that is used to encrypt the secret values of a generated classic key | [optional] 
**split_level** | **int** | The number of fragments that the DFC key will be split into | [optional] [default to 3]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


