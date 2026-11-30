# DomainsV1FolderStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Folder name, unique within the account | 
**sort_order** | **int** | Zero-based position in the folder list. Other folders shift to make room; a value past the end places the folder last. Defaults to the end of the list. | [optional] 

## Example

```python
from hostinger_api.models.domains_v1_folder_store_request import DomainsV1FolderStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DomainsV1FolderStoreRequest from a JSON string
domains_v1_folder_store_request_instance = DomainsV1FolderStoreRequest.from_json(json)
# print the JSON string representation of the object
print(DomainsV1FolderStoreRequest.to_json())

# convert the object into a dict
domains_v1_folder_store_request_dict = domains_v1_folder_store_request_instance.to_dict()
# create an instance of DomainsV1FolderStoreRequest from a dict
domains_v1_folder_store_request_from_dict = DomainsV1FolderStoreRequest.from_dict(domains_v1_folder_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


