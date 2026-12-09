# ManagedAppsV1ApplicationLogResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **str** | Container that printed the lines, as Docker Compose names it (service and replica number), or &#x60;[error]&#x60; when the logs could not be read | [optional] 
**entries** | [**List[ManagedAppsV1ApplicationLogEntryResource]**](ManagedAppsV1ApplicationLogEntryResource.md) | Array of [&#x60;ManagedApps.V1.Application.LogEntryResource&#x60;](#model/managedappsv1applicationlogentryresource) | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_log_resource import ManagedAppsV1ApplicationLogResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationLogResource from a JSON string
managed_apps_v1_application_log_resource_instance = ManagedAppsV1ApplicationLogResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationLogResource.to_json())

# convert the object into a dict
managed_apps_v1_application_log_resource_dict = managed_apps_v1_application_log_resource_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationLogResource from a dict
managed_apps_v1_application_log_resource_from_dict = ManagedAppsV1ApplicationLogResource.from_dict(managed_apps_v1_application_log_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


