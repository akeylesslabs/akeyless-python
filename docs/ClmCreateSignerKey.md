# ClmCreateSignerKey

The differences from the legacy commands are the fixes of the design: the file paths are refused over REST (S-14), the expiration events are validated for every key type, and the flags that do not fit the chosen mode are errors.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** | Key algorithm. dfc and --import: [AES128GCM, AES256GCM, AES128SIV, AES256SIV, AES128CBC, AES256CBC, RSA1024, RSA2048, RSA3072, RSA4096] (--import: RSA only); classic-key: [AES128GCM, AES256GCM, AES128SIV, AES256SIV, RSA1024, RSA2048, RSA3072, RSA4096, EC256, EC384, GPG, MLDSA44, MLDSA65, MLDSA87, MLKEM768, MLKEM1024, MLKEM768X25519] | [optional] 
**auto_rotate** | **str** | Whether to automatically rotate every rotation_interval days, or disable existing automatic rotation [true/false] | [optional] 
**cert_data_base64** | **str** | Certificate in PEM format, base64 encoded. classic-key and --import only | [optional] 
**certificate_common_name** | **str** | Common name for the generated certificate. Relevant only for --self-signed. | [optional] 
**certificate_country** | **str** | Country name for the generated certificate. Relevant only for --self-signed. | [optional] 
**certificate_digest_algo** | **str** | Digest algorithm to be used for the certificate key signing. | [optional] 
**certificate_format** | **str** |  | [optional] 
**certificate_locality** | **str** | Locality for the generated certificate. Relevant only for --self-signed. | [optional] 
**certificate_organization** | **str** | Organization name for the generated certificate. Relevant only for --self-signed. | [optional] 
**certificate_province** | **str** | Province name for the generated certificate. Relevant only for --self-signed. | [optional] 
**certificate_ttl** | **int** | TTL in days for the generated certificate. Required only for --self-signed. | [optional] 
**conf_file_data** | **str** | The csr config data in base64 encoding | [optional] 
**customer_frg_id** | **str** | The customer fragment ID that will be used to create the key. dfc and --import only | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**description** | **str** | Description of the object | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**gpg_alg** | **str** | Classic key only: the gpg algorithm when the key type is GPG | [optional] 
**hash_algorithm** | **str** | Specifies the hash algorithm used for the key&#39;s operations, available options: [SHA256, SHA384, SHA512] | [optional] [default to 'SHA256']
**_import** | **bool** | Upload an existing RSA private key as a DFC key instead of generating a key | [optional] 
**item_custom_fields** | **dict(str, str)** | Additional custom fields to associate with the item | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**key_data_base64** | **str** | The private key to import in Base64 format | [optional] 
**key_type** | **str** |  | [optional] 
**metadata** | **str** | Deprecated - use description | [optional] 
**name** | **str** | Signer key name | 
**overwrite** | **str** | Overwrite an existing key. --import only | [optional] [default to 'false']
**protection_key_name** | **str** | The name of a key that is used to encrypt the classic key value (if empty, the account default key is used). classic-key only | [optional] 
**rotation_event_in** | **list[str]** | How many days before the rotation of the item would you like to be notified | [optional] 
**rotation_interval** | **str** | The number of days to wait between every automatic rotation (dfc: 7-365, classic-key: 1-365) | [optional] 
**self_signed** | **bool** | Whether to generate a self signed certificate with the key. If set, --certificate-ttl must be provided. | [optional] 
**split_level** | **int** | The number of fragments that the item will be split into (not includes customer fragment). dfc and --import only | [optional] [default to 3]
**tag** | **list[str]** | List of the tags attached to this key | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


