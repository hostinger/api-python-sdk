# ReachV1ProfilesProfileResourceProfilesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** |  | [optional] 
**name** | **str** | Name shown to the customer, set when creating or renaming the profile. | [optional] 
**domain** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_profile_resource_profiles_inner import ReachV1ProfilesProfileResourceProfilesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesProfileResourceProfilesInner from a JSON string
reach_v1_profiles_profile_resource_profiles_inner_instance = ReachV1ProfilesProfileResourceProfilesInner.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesProfileResourceProfilesInner.to_json())

# convert the object into a dict
reach_v1_profiles_profile_resource_profiles_inner_dict = reach_v1_profiles_profile_resource_profiles_inner_instance.to_dict()
# create an instance of ReachV1ProfilesProfileResourceProfilesInner from a dict
reach_v1_profiles_profile_resource_profiles_inner_from_dict = ReachV1ProfilesProfileResourceProfilesInner.from_dict(reach_v1_profiles_profile_resource_profiles_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


