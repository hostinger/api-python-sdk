# ReachV1ProfilesUpdateRequest

New name of the profile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 

## Example

```python
from hostinger_api.models.reach_v1_profiles_update_request import ReachV1ProfilesUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesUpdateRequest from a JSON string
reach_v1_profiles_update_request_instance = ReachV1ProfilesUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesUpdateRequest.to_json())

# convert the object into a dict
reach_v1_profiles_update_request_dict = reach_v1_profiles_update_request_instance.to_dict()
# create an instance of ReachV1ProfilesUpdateRequest from a dict
reach_v1_profiles_update_request_from_dict = ReachV1ProfilesUpdateRequest.from_dict(reach_v1_profiles_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


