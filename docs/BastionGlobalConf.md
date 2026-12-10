# BastionGlobalConf

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed_access_ids** | **list[str]** | Access IDs allowed to open a Remote Access session. An empty list allows every caller that passes RBAC | [optional] 
**allowed_bastion_urls** | **list[str]** |  | [optional] 
**allowed_ssh_url** | **str** |  | [optional] 
**blocked_access_ids** | **list[str]** | Access IDs refused a Remote Access session, even when allowed | [optional] 
**default_session_ttl_minutes** | **int** |  | [optional] 
**legacy_signing_alg** | **bool** |  | [optional] 
**rdp_username_sub_claim** | **str** |  | [optional] 
**ssh_username_sub_claim** | **str** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


