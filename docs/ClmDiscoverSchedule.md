# ClmDiscoverSchedule

clmDiscoverSchedule runs a certificate discovery on a schedule. It merges the scan flags of clm discover run with the certificate migration of the Gateway (gateway-create-migration type certificate), which is what runs on a schedule: a cron expression in UTC, at most one run a day. The schedule is stored as a Gateway migration named --name.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron_expression** | **str** | Runs the discovery on this schedule in UTC: a standard five-field cron expression, at most once every 24 hours. Use this or --frequency | [optional] 
**destination_path** | **str** | The folder where the results will be saved | [optional] 
**exclude_hosts** | **str** | A comma separated list of IP addresses, CIDR ranges, or DNS names to exclude from the scan | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**frequency** | **str** | How often the discovery runs, at 00:00 UTC: daily, weekly (Sunday) or monthly (the 1st). Use this or --cron-expression | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | The name of the scheduled discovery (a Gateway migration of type certificate) | 
**ports** | **str** | A comma separated list of port ranges Examples: \&quot;80,443\&quot; or \&quot;80,443,8080-8090\&quot; or \&quot;443\&quot; | [optional] [default to '443']
**protection_key** | **str** | The name of the key that protects the certificate value | [optional] 
**scope** | **str** | The kind of the targets: cidr, ip-range or dns-list. When empty, any mix of IPs, CIDRs and DNS names is accepted | [optional] 
**targets** | **str** | A comma separated list of IPs, CIDR ranges, or DNS names to discover | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


