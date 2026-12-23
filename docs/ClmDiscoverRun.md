# ClmDiscoverRun

clmDiscoverRun starts a certificate discovery. It is a clm-only copy of the legacy certificate-discovery command (L-11) with the PRD flag names (--targets, --ports, destination-path) next to the legacy ones.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**debug** | **bool** | Debug mode | [optional] [default to False]
**destination_path** | **str** | The folder where the results will be saved | [optional] 
**exclude_hosts** | **str** | A comma separated list of IP addresses, CIDR ranges, or DNS names to exclude from the scan | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**ports** | **str** | A comma separated list of port ranges Examples: \&quot;80,443\&quot; or \&quot;80,443,8080-8090\&quot; or \&quot;443\&quot; | [optional] [default to '443']
**protection_key** | **str** | The name of the key that protects the certificate value | [optional] 
**scope** | **str** | The kind of the targets: cidr, ip-range or dns-list. When empty, any mix of IPs, CIDRs and DNS names is accepted | [optional] 
**tag** | **list[str]** | Tags added to every certificate saved by the discovery | [optional] 
**targets** | **str** | A comma separated list of IPs, CIDR ranges, or DNS names to discover | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


