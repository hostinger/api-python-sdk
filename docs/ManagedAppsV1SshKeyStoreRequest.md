# ManagedAppsV1SshKeyStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **List[str]** | SSH public key lines to add, each as in id_ed25519.pub: the type (ssh-ed25519, ecdsa-sha2-nistp256, ecdsa-sha2-nistp384 or ecdsa-sha2-nistp521), the base64 key and an optional comment. Never a private key | 

## Example

```python
from hostinger_api.models.managed_apps_v1_ssh_key_store_request import ManagedAppsV1SshKeyStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1SshKeyStoreRequest from a JSON string
managed_apps_v1_ssh_key_store_request_instance = ManagedAppsV1SshKeyStoreRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1SshKeyStoreRequest.to_json())

# convert the object into a dict
managed_apps_v1_ssh_key_store_request_dict = managed_apps_v1_ssh_key_store_request_instance.to_dict()
# create an instance of ManagedAppsV1SshKeyStoreRequest from a dict
managed_apps_v1_ssh_key_store_request_from_dict = ManagedAppsV1SshKeyStoreRequest.from_dict(managed_apps_v1_ssh_key_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


