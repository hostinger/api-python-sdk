# DomainsV1FolderUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Folder name, unique within the account | [optional] 
**sort_order** | **int** | Zero-based position in the folder list. Other folders shift to make room; a value past the end places the folder last. | [optional] 

## Example

```python
from hostinger_api.models.domains_v1_folder_update_request import DomainsV1FolderUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DomainsV1FolderUpdateRequest from a JSON string
domains_v1_folder_update_request_instance = DomainsV1FolderUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(DomainsV1FolderUpdateRequest.to_json())

# convert the object into a dict
domains_v1_folder_update_request_dict = domains_v1_folder_update_request_instance.to_dict()
# create an instance of DomainsV1FolderUpdateRequest from a dict
domains_v1_folder_update_request_from_dict = DomainsV1FolderUpdateRequest.from_dict(domains_v1_folder_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


