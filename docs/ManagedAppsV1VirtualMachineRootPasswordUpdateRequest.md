# ManagedAppsV1VirtualMachineRootPasswordUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | **str** | Root password for the virtual machine. 12 to 50 latin letters, numbers and symbols, with an uppercase letter, a lowercase letter, a number and at least one of -().&amp;@?&#39;#;/,+ (no other symbols). Known compromised passwords are rejected. | 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_root_password_update_request import ManagedAppsV1VirtualMachineRootPasswordUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineRootPasswordUpdateRequest from a JSON string
managed_apps_v1_virtual_machine_root_password_update_request_instance = ManagedAppsV1VirtualMachineRootPasswordUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineRootPasswordUpdateRequest.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_root_password_update_request_dict = managed_apps_v1_virtual_machine_root_password_update_request_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineRootPasswordUpdateRequest from a dict
managed_apps_v1_virtual_machine_root_password_update_request_from_dict = ManagedAppsV1VirtualMachineRootPasswordUpdateRequest.from_dict(managed_apps_v1_virtual_machine_root_password_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


