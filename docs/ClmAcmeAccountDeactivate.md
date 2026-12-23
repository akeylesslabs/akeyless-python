# ClmAcmeAccountDeactivate

clmAcmeAccountDeactivate deactivates or deletes an ACME account. It is a clm-only copy of the legacy deactivate-acme-account command (L-11) with the PRD aliases --issuer-name, --account-id and --delete.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** | The acme account id to deactivate | 
**delete** | **bool** | Delete the account | [optional] 
**issuer_name** | **str** | The name of the PKI certificate issuer | 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


