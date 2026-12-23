# ItemGeneralInfo

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agentic_rules** | [**AgenticRules**](AgenticRules.md) |  | [optional] 
**ai_connector** | **bool** |  | [optional] 
**cert_issue_details** | [**CertificateIssueInfo**](CertificateIssueInfo.md) |  | [optional] 
**certificate_chain_info** | [**CertificateChainInfo**](CertificateChainInfo.md) |  | [optional] 
**certificate_format** | **str** |  | [optional] 
**certificates_template_info** | [**CertificateTemplateInfo**](CertificateTemplateInfo.md) |  | [optional] 
**classic_key_details** | [**ClassicKeyDetailsInfo**](ClassicKeyDetailsInfo.md) |  | [optional] 
**cluster_gw_url** | **str** |  | [optional] 
**display_metadata** | **str** |  | [optional] 
**dynamic_secret_producer_details** | [**DynamicSecretProducerInfo**](DynamicSecretProducerInfo.md) |  | [optional] 
**expiration_events** | [**list[CertificateExpirationEvent]**](CertificateExpirationEvent.md) |  | [optional] 
**importer_info** | [**ImporterInfo**](ImporterInfo.md) |  | [optional] 
**issuer_endpoints** | [**IssuerEndpoints**](IssuerEndpoints.md) |  | [optional] 
**issuer_overview_info** | [**IssuerOverviewInfo**](IssuerOverviewInfo.md) |  | [optional] 
**lock_on_read** | **bool** |  | [optional] 
**lock_ttl** | **int** |  | [optional] 
**next_rotation_events** | [**list[NextAutoRotationEvent]**](NextAutoRotationEvent.md) |  | [optional] 
**oidc_client_info** | [**OidcClientInfo**](OidcClientInfo.md) |  | [optional] 
**password_policy** | [**PasswordPolicyInfo**](PasswordPolicyInfo.md) |  | [optional] 
**pending_rotate_on_unlock** | **bool** |  | [optional] 
**rotate_on_unlock** | **bool** |  | [optional] 
**rotated_secret_details** | [**RotatedSecretDetailsInfo**](RotatedSecretDetailsInfo.md) |  | [optional] 
**secure_remote_access_details** | [**SecureRemoteAccess**](SecureRemoteAccess.md) |  | [optional] 
**static_secret_info** | [**StaticSecretDetailsInfo**](StaticSecretDetailsInfo.md) |  | [optional] 
**tokenizer_info** | [**TokenizerInfo**](TokenizerInfo.md) |  | [optional] 
**tool_permissions_enforced** | **bool** | ToolPermissionsEnforced is reply only and never stored: true when a gateway that enforces tool permissions describes an AI connector. Absent means the process that answered does not enforce them. | [optional] 
**tool_permissions_hash** | **str** | ToolPermissionsHash is reply only: the hash of the stored tool permissions, also when none are stored. Send it back as expected_tool_permissions_hash to refuse a save over a newer tree. | [optional] 
**tools_allowed** | **int** | ToolsAllowed and ToolsTotal are reply only: the top-level tool counts of AgenticRules.ToolPermissions, set when a tree is stored. | [optional] 
**tools_total** | **int** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


