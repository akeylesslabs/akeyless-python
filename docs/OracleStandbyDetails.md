# OracleStandbyDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**failover_timeout** | **int** | Connection timeout in seconds (1-60) applied to each host attempt, defaults to 3 when empty | [optional] 
**host** | **str** | Standby DB hostname, required in Primary + Standby mode | [optional] 
**port** | **str** | Standby DB port, defaults to the primary port when empty | [optional] 
**service_name** | **str** | Standby service name, defaults to the primary service name when empty | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


