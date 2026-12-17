# HostingV1SshDeleteSshKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the key to delete, exactly as returned by &#x60;List SSH keys&#x60;. | 

## Example

```python
from hostinger_api.models.hosting_v1_ssh_delete_ssh_key_request import HostingV1SshDeleteSshKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1SshDeleteSshKeyRequest from a JSON string
hosting_v1_ssh_delete_ssh_key_request_instance = HostingV1SshDeleteSshKeyRequest.from_json(json)
# print the JSON string representation of the object
print(HostingV1SshDeleteSshKeyRequest.to_json())

# convert the object into a dict
hosting_v1_ssh_delete_ssh_key_request_dict = hosting_v1_ssh_delete_ssh_key_request_instance.to_dict()
# create an instance of HostingV1SshDeleteSshKeyRequest from a dict
hosting_v1_ssh_delete_ssh_key_request_from_dict = HostingV1SshDeleteSshKeyRequest.from_dict(hosting_v1_ssh_delete_ssh_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


