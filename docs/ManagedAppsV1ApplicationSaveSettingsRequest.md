# ManagedAppsV1ApplicationSaveSettingsRequest

Send `content`, `environment` or both. A field left out keeps the file that is on the virtual machine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | The whole docker-compose.yaml. It must parse as YAML, and the first published port must give its container port as a number (&#x60;\&quot;8080:3000\&quot;&#x60;); that service gets public port 80 | [optional] 
**environment** | **str** | The whole .env, one KEY&#x3D;value per line, written as sent: keys left out are removed. A hidden secret line sent back exactly as Get application settings returned it keeps its current value | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_save_settings_request import ManagedAppsV1ApplicationSaveSettingsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationSaveSettingsRequest from a JSON string
managed_apps_v1_application_save_settings_request_instance = ManagedAppsV1ApplicationSaveSettingsRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationSaveSettingsRequest.to_json())

# convert the object into a dict
managed_apps_v1_application_save_settings_request_dict = managed_apps_v1_application_save_settings_request_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationSaveSettingsRequest from a dict
managed_apps_v1_application_save_settings_request_from_dict = ManagedAppsV1ApplicationSaveSettingsRequest.from_dict(managed_apps_v1_application_save_settings_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


