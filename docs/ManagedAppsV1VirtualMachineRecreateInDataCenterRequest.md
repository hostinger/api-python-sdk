# ManagedAppsV1VirtualMachineRecreateInDataCenterRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data_center_id** | **int** | Data center to move the virtual machine to, from List data centers; not the one it is in | 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_recreate_in_data_center_request import ManagedAppsV1VirtualMachineRecreateInDataCenterRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineRecreateInDataCenterRequest from a JSON string
managed_apps_v1_virtual_machine_recreate_in_data_center_request_instance = ManagedAppsV1VirtualMachineRecreateInDataCenterRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineRecreateInDataCenterRequest.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_recreate_in_data_center_request_dict = managed_apps_v1_virtual_machine_recreate_in_data_center_request_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineRecreateInDataCenterRequest from a dict
managed_apps_v1_virtual_machine_recreate_in_data_center_request_from_dict = ManagedAppsV1VirtualMachineRecreateInDataCenterRequest.from_dict(managed_apps_v1_virtual_machine_recreate_in_data_center_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


