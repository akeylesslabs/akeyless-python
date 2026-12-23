# GenerateIntermediateCA

GenerateIntermediateCA provisions an intermediate CA under an eligible parent. [Deprecated: Use clm create intermediate-ca-issuer command]
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** |  | [optional] 
**allowed_domains** | **str** | Allowed domains for future leaf issuance, not inherited into the SCEP subordinate CA certificate | [optional] 
**common_name** | **str** | Optional Common Name for the intermediate CA certificate | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**destination_path** | **str** | Optional destination path, used only when SCEP is provisioned, for certificates issued by the new issuer through regular PKI issuance. SCEP-issued certificates are never stored. Not derived from the CA certificate item path. | [optional] 
**enable_scep** | **bool** | Enable SCEP issuance for static or dynamic challenge type | [optional] 
**extended_key_usage** | **str** | Extended key usage for future leaf issuance (serverauth / clientauth / codesigning) | [optional] [default to 'serverauth,clientauth']
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**max_path_len** | **int** | The maximum path length of the generated intermediate CA certificate | [optional] [default to 0]
**name** | **str** | Base path for derived intermediate CA resources | 
**parent_ca_name** | **str** | Parent PKI certificate issuer name | [optional] 
**scep_azure_target** | **str** | Existing Azure target to associate for dynamic SCEP mode | [optional] 
**scep_challenge_type** | **str** | SCEP challenge type. Supported values: static and dynamic | [optional] 
**scep_password** | **str** | SCEP static challenge password. Request-only; never returned. Not allowed for intune. | [optional] 
**split_level** | **int** | The number of fragments that the DFC key will be split into | [optional] [default to 3]
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**ttl** | **str** | Maximum TTL for certificates issued by the new intermediate issuer, supported formats are s,m,h,d | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


