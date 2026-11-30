# DomainsV1FolderManageDomainsRequest

Domains to add to, or remove from, a folder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domains** | **List[str]** | Domain names | 

## Example

```python
from hostinger_api.models.domains_v1_folder_manage_domains_request import DomainsV1FolderManageDomainsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DomainsV1FolderManageDomainsRequest from a JSON string
domains_v1_folder_manage_domains_request_instance = DomainsV1FolderManageDomainsRequest.from_json(json)
# print the JSON string representation of the object
print(DomainsV1FolderManageDomainsRequest.to_json())

# convert the object into a dict
domains_v1_folder_manage_domains_request_dict = domains_v1_folder_manage_domains_request_instance.to_dict()
# create an instance of DomainsV1FolderManageDomainsRequest from a dict
domains_v1_folder_manage_domains_request_from_dict = DomainsV1FolderManageDomainsRequest.from_dict(domains_v1_folder_manage_domains_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


