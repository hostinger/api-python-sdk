# HostingV1SshSshKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the key, unique within the hosting account. Pass it to &#x60;Delete SSH key&#x60;. | 
**public_key** | **str** | SSH public key in OpenSSH format | 
**created_at** | **datetime** | When the key was added. Null for a key found on the server that was not added through hPanel or the API. | 

## Example

```python
from hostinger_api.models.hosting_v1_ssh_ssh_key_resource import HostingV1SshSshKeyResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1SshSshKeyResource from a JSON string
hosting_v1_ssh_ssh_key_resource_instance = HostingV1SshSshKeyResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1SshSshKeyResource.to_json())

# convert the object into a dict
hosting_v1_ssh_ssh_key_resource_dict = hosting_v1_ssh_ssh_key_resource_instance.to_dict()
# create an instance of HostingV1SshSshKeyResource from a dict
hosting_v1_ssh_ssh_key_resource_from_dict = HostingV1SshSshKeyResource.from_dict(hosting_v1_ssh_ssh_key_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


