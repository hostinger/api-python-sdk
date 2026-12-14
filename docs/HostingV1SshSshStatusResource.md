# HostingV1SshSshStatusResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_enabled** | **bool** | Whether SSH access is turned on for the hosting account | 

## Example

```python
from hostinger_api.models.hosting_v1_ssh_ssh_status_resource import HostingV1SshSshStatusResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1SshSshStatusResource from a JSON string
hosting_v1_ssh_ssh_status_resource_instance = HostingV1SshSshStatusResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1SshSshStatusResource.to_json())

# convert the object into a dict
hosting_v1_ssh_ssh_status_resource_dict = hosting_v1_ssh_ssh_status_resource_instance.to_dict()
# create an instance of HostingV1SshSshStatusResource from a dict
hosting_v1_ssh_ssh_status_resource_from_dict = HostingV1SshSshStatusResource.from_dict(hosting_v1_ssh_ssh_status_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


