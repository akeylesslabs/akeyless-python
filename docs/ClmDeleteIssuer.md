# ClmDeleteIssuer

clmDeleteIssuer deletes a PKI certificate issuer. It is a clm-only copy of the legacy delete-item command (L-11) that refuses an item that is not a PKI certificate issuer.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessibility** | **str** | for personal password manager | [optional] [default to 'regular']
**delete_immediately** | **bool** | When delete-in-days&#x3D;-1, must be set | [optional] [default to False]
**delete_in_days** | **int** | The number of days to wait before deleting the item (relevant for keys only) | [optional] [default to 7]
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Item name | 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**version** | **int** | The specific version you want to delete - 0&#x3D;last version, -1&#x3D;entire item with all versions (default) | [optional] [default to -1]
**cascade** | **bool** | Also delete the issuers linked below this issuer (their child issuers, recursively) | [optional] [default to False]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


