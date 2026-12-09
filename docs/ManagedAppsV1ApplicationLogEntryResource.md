# ManagedAppsV1ApplicationLogEntryResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **str** | When the container printed the line; empty for notes such as a truncation notice | [optional] 
**line** | **str** | Log line without colour codes | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_log_entry_resource import ManagedAppsV1ApplicationLogEntryResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationLogEntryResource from a JSON string
managed_apps_v1_application_log_entry_resource_instance = ManagedAppsV1ApplicationLogEntryResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationLogEntryResource.to_json())

# convert the object into a dict
managed_apps_v1_application_log_entry_resource_dict = managed_apps_v1_application_log_entry_resource_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationLogEntryResource from a dict
managed_apps_v1_application_log_entry_resource_from_dict = ManagedAppsV1ApplicationLogEntryResource.from_dict(managed_apps_v1_application_log_entry_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


