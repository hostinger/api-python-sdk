# ManagedAppsV1ApplicationRunActionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**params** | **Dict[str, object]** | Action parameters, such as &#x60;code&#x60; for &#x60;channels.telegram.pairing.approve&#x60;; checked per action, unknown keys are dropped | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_run_action_request import ManagedAppsV1ApplicationRunActionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationRunActionRequest from a JSON string
managed_apps_v1_application_run_action_request_instance = ManagedAppsV1ApplicationRunActionRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationRunActionRequest.to_json())

# convert the object into a dict
managed_apps_v1_application_run_action_request_dict = managed_apps_v1_application_run_action_request_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationRunActionRequest from a dict
managed_apps_v1_application_run_action_request_from_dict = ManagedAppsV1ApplicationRunActionRequest.from_dict(managed_apps_v1_application_run_action_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


