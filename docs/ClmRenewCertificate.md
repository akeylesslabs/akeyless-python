# ClmRenewCertificate

clmRenewCertificate renews a PKI certificate. It is a clm-only copy of the legacy renew-certificate command (L-11), including the provisioning-aware path.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generate_key** | **bool** | Generate a new key as part of the certificate renewal | [optional] 
**issuer_name** | **str** | The name of the PKI certificate issuer | [optional] 
**item_id** | **int** | Certificate item id | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Certificate name | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**ttl** | **str** | The lifetime of the renewed certificate | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


