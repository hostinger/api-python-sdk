# ReachV1ProfilesCreateRequest

Profile to create on one of the customer's Reach plans

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **int** | Resource ID of the plan, as returned by the list profiles endpoint. | 
**name** | **str** | Name shown to the customer. Without it Reach falls back to the brand name or domain. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_create_request import ReachV1ProfilesCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesCreateRequest from a JSON string
reach_v1_profiles_create_request_instance = ReachV1ProfilesCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesCreateRequest.to_json())

# convert the object into a dict
reach_v1_profiles_create_request_dict = reach_v1_profiles_create_request_instance.to_dict()
# create an instance of ReachV1ProfilesCreateRequest from a dict
reach_v1_profiles_create_request_from_dict = ReachV1ProfilesCreateRequest.from_dict(reach_v1_profiles_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


