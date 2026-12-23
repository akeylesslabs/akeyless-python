# ClmImportCertificate

clmImportCertificate imports an existing certificate (and optionally its private key) as a certificate item. It is a clm-only copy of the legacy create-certificate command (L-11). The differences are the PRD flag names (the legacy spellings stay as aliases) and the refusal of file paths over REST (S-14).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cert_data_base64** | **str** | Content of the certificate in a Base64 format. | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**description** | **str** | Description of the object | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**format** | **str** | Format of the certificate and private key, possible values: cer,crt,pem,pfx,p12. Required when passing inline certificate content with --cert-data-base64 or --key-data-base64, otherwise format is derived from the file extension. | [optional] [default to 'pem']
**item_custom_fields** | **dict(str, str)** | Additional custom fields to associate with the item | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**key** | **str** | The name of a key to use to encrypt the certificate&#39;s key (if empty, the account default protectionKey key will be used) | [optional] 
**key_data_base64** | **str** | Content of the certificate&#39;s private key in a Base64 format. | [optional] 
**metadata** | **str** | Deprecated - use description | [optional] 
**name** | **str** | Certificate name | 
**tag** | **list[str]** | Add tags attached to this object | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


