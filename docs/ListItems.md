# ListItems

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessibility** | **str** | for personal password manager | [optional] [default to 'regular']
**advanced_filter** | **str** | Filter by item name/username/website or part of it | [optional] 
**ai_connector_only** | **bool** | Filter by items that are AI connectors. Folders under the path are still listed. An older gateway or SaaS ignores it and returns the unfiltered list, which --minimal-view cannot reveal because it omits the marker. | [optional] [default to False]
**ara_only** | **bool** | Filter by AI connectors that an ARA rule lets the caller use | [optional] [default to False]
**auto_pagination** | **str** | Retrieve all items using pagination, when disabled retrieving only first 1000 items | [optional] [default to 'enabled']
**current_folder** | **bool** | List only items in the current folder (excludes subfolders) | [optional] [default to False]
**filter** | **str** | Filter by item name or part of it | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**minimal_view** | **bool** | Show only basic information of the items | [optional] 
**modified_after** | **int** | List only secrets modified after specified date (in unix time) | [optional] 
**pagination_token** | **str** | Next page reference | [optional] 
**path** | **str** | Path to folder | [optional] 
**sra_only** | **bool** | Filter by items with SRA functionality enabled | [optional] [default to False]
**sub_types** | **list[str]** | The item sub types to filter by: generic, password, file, a dynamic secret type (e.g. aws, mysql) or a rotated secret target type. Items match when any value matches. A rotated secret on a linked target matches linked, not its parent target type. | [optional] 
**tag** | **str** | Filter by item tag | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**type** | **list[str]** | The item types list of the requested items. In case it is empty, all types of items will be returned. options: [key, static-secret, dynamic-secret, classic-key] | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


