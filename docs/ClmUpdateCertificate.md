# ClmUpdateCertificate

clmUpdateCertificate updates a certificate item (value mode) or the certificate of a classic key (classic-key mode, selected by --signer-key-name). It is a clm-only copy of the legacy update-certificate-value and update-classic-key-certificate commands (L-11). The differences are --new-name (applied after the update) and the refusal of file paths over REST (S-14).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**add_tag** | **list[str]** | List of the new tags that will be attached to this item | [optional] 
**cert_file_data** | **str** | PEM Certificate in a Base64 format (classic-key mode) | [optional] 
**certificate_format** | **str** |  | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**description** | **str** | Description of the object | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**format** | **str** | CertificateFormat of the certificate and private key, possible values: cer,crt,pem,pfx,p12. | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**keep_prev_version** | **str** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] 
**key** | **str** | The name of a key to use to encrypt the certificate&#39;s key (if empty, the account default protectionKey key will be used) | [optional] 
**key_data** | **str** | Content of the certificate&#39;s private key in a Base64 format. | [optional] 
**metadata** | **str** | Deprecated - use description | [optional] 
**name** | **str** | Certificate name (value mode) | [optional] 
**new_name** | **str** | The new certificate name | [optional] 
**rm_tag** | **list[str]** | List of the existent tags that will be removed from this item | [optional] 
**signer_key_name** | **str** | The name of the classic key whose certificate is updated (classic-key mode) | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**value** | **str** | Content of the certificate in a Base64 format. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


