# ReachV1ProfilesProfileResource

A Reach plan (subscription) and the profiles it holds. Despite the schema name, each item is a plan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limits** | [**ReachV1ProfilesProfileResourceLimits**](ReachV1ProfilesProfileResourceLimits.md) |  | [optional] 
**is_trial** | **bool** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 
**resource_id** | **int** |  | [optional] 
**status** | **str** | Plan status: &#x60;active&#x60;, &#x60;suspended&#x60; or &#x60;deleted&#x60;. Applies to every profile in &#x60;profiles&#x60;; profiles have no status of their own. | [optional] 
**profiles** | [**List[ReachV1ProfilesProfileResourceProfilesInner]**](ReachV1ProfilesProfileResourceProfilesInner.md) | Profiles on this plan, from zero up to &#x60;limits.profiles_limit&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_profile_resource import ReachV1ProfilesProfileResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesProfileResource from a JSON string
reach_v1_profiles_profile_resource_instance = ReachV1ProfilesProfileResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesProfileResource.to_json())

# convert the object into a dict
reach_v1_profiles_profile_resource_dict = reach_v1_profiles_profile_resource_instance.to_dict()
# create an instance of ReachV1ProfilesProfileResource from a dict
reach_v1_profiles_profile_resource_from_dict = ReachV1ProfilesProfileResource.from_dict(reach_v1_profiles_profile_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


