# ManagedAppsV1SshKeySshKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Key type and base64 key; send it in &#x60;keys&#x60; to remove the key | [optional] 
**comment** | **str** | Comment after the key, usually where the key comes from | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_ssh_key_ssh_key_resource import ManagedAppsV1SshKeySshKeyResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1SshKeySshKeyResource from a JSON string
managed_apps_v1_ssh_key_ssh_key_resource_instance = ManagedAppsV1SshKeySshKeyResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1SshKeySshKeyResource.to_json())

# convert the object into a dict
managed_apps_v1_ssh_key_ssh_key_resource_dict = managed_apps_v1_ssh_key_ssh_key_resource_instance.to_dict()
# create an instance of ManagedAppsV1SshKeySshKeyResource from a dict
managed_apps_v1_ssh_key_ssh_key_resource_from_dict = ManagedAppsV1SshKeySshKeyResource.from_dict(managed_apps_v1_ssh_key_ssh_key_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


