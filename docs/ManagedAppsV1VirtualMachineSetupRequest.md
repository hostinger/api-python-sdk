# ManagedAppsV1VirtualMachineSetupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data_center_id** | **int** | Data center to create the virtual machine in | 
**catalog_application_id** | **int** | Catalog app to deploy once the virtual machine is running. Leave it out for a virtual machine running Debian 13 with Docker and no app; a catalog app can be deployed onto it later | [optional] 
**environment** | **str** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value, or a hidden secret copied from Get application settings, is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD create the owner account: the password is stored only as a hash, and both settings are removed once the app runs. Only with catalog_application_id | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_virtual_machine_setup_request import ManagedAppsV1VirtualMachineSetupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1VirtualMachineSetupRequest from a JSON string
managed_apps_v1_virtual_machine_setup_request_instance = ManagedAppsV1VirtualMachineSetupRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1VirtualMachineSetupRequest.to_json())

# convert the object into a dict
managed_apps_v1_virtual_machine_setup_request_dict = managed_apps_v1_virtual_machine_setup_request_instance.to_dict()
# create an instance of ManagedAppsV1VirtualMachineSetupRequest from a dict
managed_apps_v1_virtual_machine_setup_request_from_dict = ManagedAppsV1VirtualMachineSetupRequest.from_dict(managed_apps_v1_virtual_machine_setup_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


