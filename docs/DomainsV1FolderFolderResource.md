# DomainsV1FolderFolderResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Folder ID | [optional] 
**name** | **str** | Folder name | [optional] 
**sort_order** | **int** | Zero-based position of the folder in the folder list | [optional] 
**domains_count** | **int** | Number of domains in the folder | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource

# TODO update the JSON string below
json = "{}"
# create an instance of DomainsV1FolderFolderResource from a JSON string
domains_v1_folder_folder_resource_instance = DomainsV1FolderFolderResource.from_json(json)
# print the JSON string representation of the object
print(DomainsV1FolderFolderResource.to_json())

# convert the object into a dict
domains_v1_folder_folder_resource_dict = domains_v1_folder_folder_resource_instance.to_dict()
# create an instance of DomainsV1FolderFolderResource from a dict
domains_v1_folder_folder_resource_from_dict = DomainsV1FolderFolderResource.from_dict(domains_v1_folder_folder_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


