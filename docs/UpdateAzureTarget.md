# UpdateAzureTarget

updateAzureTarget is a command that updates an existing target. [Deprecated: Use target-update-azure command]
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**azure_cloud** | **str** | Azure cloud environment to use. Values: AzureCloud (default), AzureUSGovernment, AzureChinaCloud. | [optional] [default to 'AzureCloud']
**client_id** | **str** | Azure client/application id | [optional] 
**client_secret** | **str** | Azure client secret | [optional] 
**comment** | **str** | Deprecated - use description | [optional] 
**connection_type** | **str** | Type of connection [credentials/cloud-identity] | [optional] [default to 'credentials']
**custom_field** | **dict(str, str)** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: --custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 | [optional] 
**description** | **str** | Description of the object | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**keep_prev_version** | **str** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] 
**key** | **str** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] 
**lock_on_read** | **str** | Lock this secret after each successful value read | [optional] 
**lock_ttl** | **str** | Lock TTL in minutes | [optional] 
**max_versions** | **str** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**name** | **str** | Target name | 
**new_name** | **str** | New target name | [optional] 
**resource_group_name** | **str** | The Resource Group name in your Azure subscription | [optional] 
**resource_name** | **str** | The name of the relevant Resource | [optional] 
**rotate_on_unlock** | **str** | Rotate this secret after it is unlocked | [optional] 
**subscription_id** | **str** | Azure Subscription Id | [optional] 
**tenant_id** | **str** | Azure tenant id | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**update_version** | **bool** | Deprecated | [optional] 
**use_gw_cloud_identity** | **bool** | Use the GW&#39;s Cloud IAM [Deprecated: Use connection-type&#x3D;cloud-identity] | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


