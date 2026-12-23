# ClmListParams

ClmListParams is the exported alias of clmListParams, for embedding (the flag parser cannot fill an embedded unexported type).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessibility** | **str** | for personal password manager | [optional] [default to 'regular']
**advanced_filter** | **str** | Filter by item name/username/website or part of it | [optional] 
**auto_pagination** | **str** | Retrieve all items using pagination, when disabled retrieving only first 1000 items | [optional] [default to 'enabled']
**current_folder** | **bool** | List only items in the current folder (excludes subfolders) | [optional] [default to False]
**filter** | **str** | Filter by item name or part of it | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**minimal_view** | **bool** | Show only basic information of the items | [optional] 
**modified_after** | **int** | List only items modified after specified date (in unix time) | [optional] 
**pagination_token** | **str** | Next page reference | [optional] 
**path** | **str** | Path to folder | [optional] 
**tag** | **str** | Filter by item tag | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


