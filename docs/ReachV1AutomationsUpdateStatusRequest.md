# ReachV1AutomationsUpdateStatusRequest

Turn an automation on, pause it or move it back to draft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | &#x60;active&#x60; starts sending email to contacts who meet the trigger. &#x60;paused&#x60; stops it; contacts already in the workflow wait until it is resumed. &#x60;draft&#x60; takes it back to editing. | 

## Example

```python
from hostinger_api.models.reach_v1_automations_update_status_request import ReachV1AutomationsUpdateStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1AutomationsUpdateStatusRequest from a JSON string
reach_v1_automations_update_status_request_instance = ReachV1AutomationsUpdateStatusRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1AutomationsUpdateStatusRequest.to_json())

# convert the object into a dict
reach_v1_automations_update_status_request_dict = reach_v1_automations_update_status_request_instance.to_dict()
# create an instance of ReachV1AutomationsUpdateStatusRequest from a dict
reach_v1_automations_update_status_request_from_dict = ReachV1AutomationsUpdateStatusRequest.from_dict(reach_v1_automations_update_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


