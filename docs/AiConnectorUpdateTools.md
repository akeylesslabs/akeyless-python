# AiConnectorUpdateTools

init and the --tool, --sub-tool and --remove-sub-tool flags scan the connector on the gateway first: names are checked against the scan, and a tool set with --tool moves to the scan's catalog revision. --tools-json and clear do not scan.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clear** | **bool** | Remove the tool permissions, so tools are not restricted | [optional] 
**expected_hash** | **str** | Hash of the tool permissions the caller read (tool_permissions_hash of describe-item). The update is refused when they changed since | [optional] 
**init** | **bool** | Start the tool permissions of a connector that has none: every scanned tool is allowed | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Name of the AI connector | 
**oauth_state** | **str** | State of a finished OAuth sign-in | [optional] 
**remove_sub_tool** | **list[str]** | Stored sub-commands to delete, in tool/sub-command format | [optional] 
**sub_tool** | **list[str]** | Sub-command states in tool/sub-command&#x3D;allowed|blocked format | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**tool** | **list[str]** | Tool states in tool&#x3D;allowed|blocked format | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


