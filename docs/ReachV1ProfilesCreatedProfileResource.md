# ReachV1ProfilesCreatedProfileResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_created_profile_resource import ReachV1ProfilesCreatedProfileResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesCreatedProfileResource from a JSON string
reach_v1_profiles_created_profile_resource_instance = ReachV1ProfilesCreatedProfileResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesCreatedProfileResource.to_json())

# convert the object into a dict
reach_v1_profiles_created_profile_resource_dict = reach_v1_profiles_created_profile_resource_instance.to_dict()
# create an instance of ReachV1ProfilesCreatedProfileResource from a dict
reach_v1_profiles_created_profile_resource_from_dict = ReachV1ProfilesCreatedProfileResource.from_dict(reach_v1_profiles_created_profile_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


