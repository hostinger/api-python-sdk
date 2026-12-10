# ManagedAppsV1VirtualMachineRecreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**catalog_application_id** | **int** | Catalog app to deploy on the recreated virtual machine; may be the app it already runs | 
**environment** | **str** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value, or a hidden secret copied from Get application settings, is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD create the owner account: the password is stored only as a hash, and both settings are removed once the app runs | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_recreate_request import ManagedAppsV1VirtualMachineRecreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineRecreateRequest from a JSON string
managed_apps_v1_virtual_machine_recreate_request_instance = ManagedAppsV1VirtualMachineRecreateRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineRecreateRequest.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_recreate_request_dict = managed_apps_v1_virtual_machine_recreate_request_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineRecreateRequest from a dict
managed_apps_v1_virtual_machine_recreate_request_from_dict = ManagedAppsV1VirtualMachineRecreateRequest.from_dict(managed_apps_v1_virtual_machine_recreate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


