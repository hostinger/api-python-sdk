# ReachV1ProfilesDomainsSpfFindingResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Machine code of the problem, such as &#x60;spf.multiple_records&#x60; or &#x60;spf.lookup_limit_exceeded&#x60;. | [optional] 
**params** | **object** | Values that explain the problem, such as the offending &#x60;domain&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_spf_finding_resource import ReachV1ProfilesDomainsSpfFindingResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsSpfFindingResource from a JSON string
reach_v1_profiles_domains_spf_finding_resource_instance = ReachV1ProfilesDomainsSpfFindingResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsSpfFindingResource.to_json())

# convert the object into a dict
reach_v1_profiles_domains_spf_finding_resource_dict = reach_v1_profiles_domains_spf_finding_resource_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsSpfFindingResource from a dict
reach_v1_profiles_domains_spf_finding_resource_from_dict = ReachV1ProfilesDomainsSpfFindingResource.from_dict(reach_v1_profiles_domains_spf_finding_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


