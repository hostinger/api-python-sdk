# ManagedAppsV1VirtualMachineDomainResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fqdn** | **str** | Host name without scheme | [optional] 
**is_primary** | **bool** | Whether the app opens on this domain | [optional] 
**state** | **str** | &#x60;pending&#x60; until the domain answers, &#x60;deleted&#x60; once the virtual machine is destroyed | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_domain_resource import ManagedAppsV1VirtualMachineDomainResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineDomainResource from a JSON string
managed_apps_v1_virtual_machine_domain_resource_instance = ManagedAppsV1VirtualMachineDomainResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineDomainResource.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_domain_resource_dict = managed_apps_v1_virtual_machine_domain_resource_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineDomainResource from a dict
managed_apps_v1_virtual_machine_domain_resource_from_dict = ManagedAppsV1VirtualMachineDomainResource.from_dict(managed_apps_v1_virtual_machine_domain_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


