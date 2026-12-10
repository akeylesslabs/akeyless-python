# ARAAllowedHosts

The three field groups have different lifetimes, and a client that saves back what it read must get the same stored result: Stored: HostProviderType always, Hosts in explicit mode, TargetIDs in target mode. Nothing else reaches the DB. Request only: Targets, the linked-target names in target mode. TargetIDs sent by a client is ignored and overwritten from the resolved names. Reply only (describe-item): Targets, and in target mode Hosts and TargetHosts expanded from the linked targets.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host_provider_type** | **str** |  | [optional] 
**hosts** | **list[str]** |  | [optional] 
**target_hosts** | [**list[TargetNameWithHosts]**](TargetNameWithHosts.md) |  | [optional] 
**target_ids** | **list[int]** |  | [optional] 
**targets** | **list[str]** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


