# GatewayUpdateRemoteAccess

gatewayUpdateRemoteAccess is a command that update remote access config
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_agent_forwarding** | **str** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts [true/false] | [optional] 
**allow_port_forwarding** | **str** | Allow SSH port forwarding through the bastion [true/false] | [optional] 
**allowed_access_ids** | **list[str]** | Access ID allowed to open Remote Access sessions. Repeat the flag to list several. When the list is not empty, only the listed access IDs can connect. Pass an empty value to clear the list | [optional] 
**allowed_ssh_url** | **str** | Specify a valid SSH-URL to tunnel to SSH session | [optional] [default to 'use-existing']
**allowed_urls** | **str** | List of valid URLs to redirect from the Portal back to the remote access server (in a comma-delimited list) | [optional] [default to 'use-existing']
**blocked_access_ids** | **list[str]** | Access ID refused Remote Access sessions, even when allowed. Repeat the flag to list several. Pass an empty value to clear the list | [optional] 
**capture_keystrokes** | **str** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts [true/false] | [optional] 
**capture_output** | **str** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded [true/false] | [optional] 
**default_session_ttl_minutes** | **str** | Default session TTL in minutes | [optional] [default to 'use-existing']
**hide_session_recording** | **str** | Specifies whether to show/hide if the session is currently recorded [true/false] | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**kexalgs** | **str** | Decide which algorithm will be used as part of the SSH initial hand-shake process | [optional] [default to 'use-existing']
**keyboard_layout** | **str** | Enable support for additional keyboard layouts | [optional] [default to 'use-existing']
**legacy_ssh_algorithm** | **str** | Signs SSH certificates using legacy ssh-rsa-cert-01@openssh.com signing algorithm [true/false] | [optional] 
**mask_patterns** | **list[str]** | An additional RE2 regular expression for redacting values from SSH session logs. Repeat the flag to add more patterns, or pass an empty value to remove all custom patterns | [optional] 
**mask_secrets** | **str** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] [true/false] | [optional] 
**rdp_target_configuration** | **str** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional] [default to 'use-existing']
**ssh_target_configuration** | **str** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional] [default to 'use-existing']
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


