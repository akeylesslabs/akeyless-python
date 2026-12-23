# ClmGetCertificate

clmGetCertificate gets the value of a certificate item. It is a clm-only copy of the legacy get-certificate-value command (L-11). The differences are the PRD flags: --output-format (alias of --format) and --include-chain (the inverse of --leaf-only).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_id** | **str** | Certificate display ID | [optional] 
**extract_pem** | **bool** | If set, a certificate stored as pfx/p12 is returned as a PEM chain and a PEM private key instead of the stored file | [optional] 
**ignore_cache** | **str** | Retrieve the Secret value without checking the Gateway&#39;s cache [true/false]. This flag is only relevant when using the RestAPI | [optional] [default to 'false']
**include_chain** | **str** | Whether to download the full chain [true/false]. false is the same as --leaf-only. Cannot be used together with --leaf-only | [optional] 
**include_private_key** | **bool** | If set, includes the private key in the pfx/jks file, only relevant when format is pfx or jks. For a certificate imported as pfx, it also lets format pfx without a password return the stored file as it is | [optional] 
**issuance_token** | **str** | Token for getting the issued certificate | [optional] 
**issuer_name** | **str** | The parent PKI Certificate Issuer&#39;s name of the certificate, required when used with display-id and token | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**leaf_only** | **bool** | If set, downloads only the leaf certificate instead of the full chain, only available for certificates issued with split certificate chain enabled | [optional] 
**name** | **str** | Certificate name | [optional] 
**output_format** | **str** | Format to download the certificate in [pem/pfx/jks], jks requires a password, and so does pfx unless the certificate was imported as pfx and --include-private-key is set (then it is downloaded as it is, with its private key) | [optional] [default to 'pem']
**password** | **str** | Password to protect the pfx/jks file, required when format is jks, and when format is pfx unless the certificate was imported as pfx and --include-private-key is set (then it is downloaded as it is, with its private key) | [optional] 
**pki_cert** | **str** | The PKI certificate to verify, as signed by the classic key | [optional] 
**signer_key_name** | **str** | The classic key to verify the certificate with (the legacy verify-pki-cert-with-classic-key) | [optional] 
**signer_key_version** | **int** | The classic key version | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**verify** | **bool** | Verify the certificate against its chain | [optional] 
**version** | **int** | Certificate version | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


