# DynamicSecretUpdateGitlab

dynamicSecretUpdateGitlab is a command that updates gitlab dynamic secret
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ara_enabled** | **bool** | Deprecated, use update-item. Enable or disable Agentic Runtime Authority rule enforcement for this item. | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**description** | **str** | Description of the object | [optional] 
**enable_agentic_runtime_authority** | **bool** | Deprecated, use update-item. Turns Agentic Runtime Authority on or off for this item. | [optional] 
**enable_ai_quorum** | **bool** | Deprecated, use update-item. Turns on AI Quorum checks for this item. | [optional] 
**gitlab_access_token** | **str** | Gitlab access token | [optional] 
**gitlab_access_type** | **str** | Gitlab access token type [project,group] | 
**gitlab_certificate** | **str** | Gitlab tls certificate (base64 encoded) | [optional] 
**gitlab_role** | **str** | Gitlab role | [optional] 
**gitlab_token_scopes** | **str** | Comma-separated list of access token scopes to grant | 
**gitlab_url** | **str** | Gitlab base url | [optional] [default to 'https://gitlab.com/']
**group_name** | **str** | Gitlab group name, required for access-type&#x3D;group | [optional] 
**input_rule** | **list[str]** | Deprecated, use update-item. Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) | [optional] 
**installation_organization** | **str** | Gitlab project name, required for access-type&#x3D;project | [optional] 
**item_custom_fields** | **dict(str, str)** | Additional custom fields to associate with the item | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Dynamic secret name | 
**new_name** | **str** | Dynamic secret name | [optional] 
**output_rule** | **list[str]** | Deprecated, use update-item. Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) | [optional] 
**skip_dry_run** | **bool** | If set, dry-run will be skipped [true/false] | [optional] 
**tags** | **list[str]** | Add tags attached to this object | [optional] 
**target_name** | **str** | Target name | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**ttl** | **str** | Access Token TTL | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


