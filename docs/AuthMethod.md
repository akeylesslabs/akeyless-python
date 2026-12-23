# AuthMethod

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_date** | **datetime** |  | [optional] 
**access_date_display** | **str** |  | [optional] 
**access_info** | [**AuthMethodAccessInfo**](AuthMethodAccessInfo.md) |  | [optional] 
**account_id** | **str** |  | [optional] 
**associated_gw_ids** | **list[int]** |  | [optional] 
**auth_method_access_id** | **str** |  | [optional] 
**auth_method_additional_data** | [**AuthMethodAdditionalData**](AuthMethodAdditionalData.md) |  | [optional] 
**auth_method_id** | **int** |  | [optional] 
**auth_method_name** | **str** |  | [optional] 
**auth_method_roles_assoc** | [**list[AuthMethodRoleAssociation]**](AuthMethodRoleAssociation.md) |  | [optional] 
**bookmark_login_url_template** | **str** | BookmarkLoginURLTemplate is an OIDC/SAML login URL template for console bookmarks. SaaS-owned methods use {redirect_uri} for client substitution; AuthViaGw embeds the GW console callback. | [optional] 
**client_permissions** | **list[str]** |  | [optional] 
**creation_date** | **datetime** |  | [optional] 
**delete_protection** | **bool** |  | [optional] 
**description** | **str** |  | [optional] 
**expiration_events** | [**list[AuthExpirationEvent]**](AuthExpirationEvent.md) |  | [optional] 
**is_approved** | **bool** |  | [optional] 
**modification_date** | **datetime** |  | [optional] 
**owner** | **str** |  | [optional] 
**tags** | **list[str]** |  | [optional] 
**uid_expiration_events** | [**list[UidExpirationEvent]**](UidExpirationEvent.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


