# SshBastionConf

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_agent_forwarding** | **bool** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts (default false) | [optional] 
**allow_port_forwarding** | **bool** | Allow SSH port forwarding through the bastion (default false) | [optional] 
**capture_keystrokes** | **bool** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts (default false) | [optional] 
**capture_output** | **bool** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded (default true) | [optional] 
**hide_session_recording** | **bool** |  | [optional] 
**kexalgs** | **str** |  | [optional] 
**log_forwarding** | [**LogForwardingConfigPart**](LogForwardingConfigPart.md) |  | [optional] 
**mask_patterns** | **list[str]** | Additional RE2 regular expressions for redacting values from SSH session logs | [optional] 
**mask_secrets** | **bool** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] (default true) | [optional] 
**recording_locked** | **list[str]** | Recording settings fixed by a bastion&#39;s deployment configuration, shown read only. Ignored on update | [optional] 
**session_termination** | [**SshBastionSessionTermination**](SshBastionSessionTermination.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


