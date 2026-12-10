# ManagedAppsV1SshKeyDestroyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **List[str]** | The &#x60;key&#x60; of each SSH key to remove, as the SSH key list returns it. Every line of that key on the virtual machine is removed, whatever its comment | 

## Example

```python
from hostinger_api.models.managed_apps_v1_ssh_key_destroy_request import ManagedAppsV1SshKeyDestroyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1SshKeyDestroyRequest from a JSON string
managed_apps_v1_ssh_key_destroy_request_instance = ManagedAppsV1SshKeyDestroyRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1SshKeyDestroyRequest.to_json())

# convert the object into a dict
managed_apps_v1_ssh_key_destroy_request_dict = managed_apps_v1_ssh_key_destroy_request_instance.to_dict()
# create an instance of ManagedAppsV1SshKeyDestroyRequest from a dict
managed_apps_v1_ssh_key_destroy_request_from_dict = ManagedAppsV1SshKeyDestroyRequest.from_dict(managed_apps_v1_ssh_key_destroy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


