# ManagedAppsV1VirtualMachineVirtualMachineResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Virtual machine ID | [optional] 
**hostname** | **str** |  | [optional] 
**data_center** | [**ManagedAppsV1DataCenterDataCenterResource**](ManagedAppsV1DataCenterDataCenterResource.md) |  | [optional] 
**state** | **str** | &#x60;initial&#x60; until the virtual machine is set up | [optional] 
**action_lock** | **str** | Whether an action is in progress on the virtual machine | [optional] 
**domains** | [**List[ManagedAppsV1VirtualMachineDomainResource]**](ManagedAppsV1VirtualMachineDomainResource.md) | Array of [&#x60;ManagedApps.V1.VirtualMachine.DomainResource&#x60;](#model/managedappsv1virtualmachinedomainresource) | [optional] 
**ip_addresses** | **List[str]** |  | [optional] 
**cpu_count** | **int** |  | [optional] 
**memory_bytes** | **int** |  | [optional] 
**disk_bytes** | **int** |  | [optional] 
**bandwidth_bytes** | **int** | Monthly bandwidth quota, &#x60;null&#x60; until one is assigned | [optional] 
**applications** | [**List[ManagedAppsV1ApplicationApplicationResource]**](ManagedAppsV1ApplicationApplicationResource.md) | Array of [&#x60;ManagedApps.V1.Application.ApplicationResource&#x60;](#model/managedappsv1applicationapplicationresource) | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_virtual_machine_resource import ManagedAppsV1VirtualMachineVirtualMachineResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineVirtualMachineResource from a JSON string
managed_apps_v1_virtual_machine_virtual_machine_resource_instance = ManagedAppsV1VirtualMachineVirtualMachineResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineVirtualMachineResource.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_virtual_machine_resource_dict = managed_apps_v1_virtual_machine_virtual_machine_resource_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineVirtualMachineResource from a dict
managed_apps_v1_virtual_machine_virtual_machine_resource_from_dict = ManagedAppsV1VirtualMachineVirtualMachineResource.from_dict(managed_apps_v1_virtual_machine_virtual_machine_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


