# GatewayRevokeTmpUsers

gatewayRevokeTmpUsers is a command that revoke producer tmp user [Deprecated: Use dynamic-secret-tmp-creds-delete command]
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ara_enabled** | **bool** | Deprecated, use update-item. Enable or disable Agentic Runtime Authority rule enforcement for this item. | [optional] 
**enable_agentic_runtime_authority** | **bool** | Deprecated, use update-item. Turns Agentic Runtime Authority on or off for this item. | [optional] 
**enable_ai_quorum** | **bool** | Deprecated, use update-item. Turns on AI Quorum checks for this item. | [optional] 
**host** | **str** | Host | [optional] 
**input_rule** | **list[str]** | Deprecated, use update-item. Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Dynamic secret name | 
**output_rule** | **list[str]** | Deprecated, use update-item. Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) | [optional] 
**revoke_all** | **bool** | Revoke All Temp Creds | [optional] 
**skip_dry_run** | **bool** | If set, dry-run will be skipped [true/false] | [optional] 
**soft_delete** | **bool** | Soft Delete | [optional] 
**tmp_creds_id** | **str** | Tmp Creds ID | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


