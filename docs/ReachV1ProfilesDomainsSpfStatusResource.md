# ReachV1ProfilesDomainsSpfStatusResource

SPF record of the connected sending domain and what is wrong with it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | [optional] 
**record** | **str** | SPF record found on the domain, &#x60;null&#x60; when there is none. | [optional] 
**is_valid** | **bool** | &#x60;false&#x60; whenever &#x60;errors&#x60; is not empty. | [optional] 
**total_lookups** | **int** | DNS lookups the record needs. | [optional] 
**lookup_limit** | **int** | Most DNS lookups SPF allows. | [optional] 
**errors** | [**List[ReachV1ProfilesDomainsSpfFindingResource]**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that make SPF fail. | [optional] 
**warnings** | [**List[ReachV1ProfilesDomainsSpfFindingResource]**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that do not make SPF fail yet. | [optional] 
**tree** | [**ReachV1ProfilesDomainsSpfTreeNodeResource**](ReachV1ProfilesDomainsSpfTreeNodeResource.md) |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_spf_status_resource import ReachV1ProfilesDomainsSpfStatusResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsSpfStatusResource from a JSON string
reach_v1_profiles_domains_spf_status_resource_instance = ReachV1ProfilesDomainsSpfStatusResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsSpfStatusResource.to_json())

# convert the object into a dict
reach_v1_profiles_domains_spf_status_resource_dict = reach_v1_profiles_domains_spf_status_resource_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsSpfStatusResource from a dict
reach_v1_profiles_domains_spf_status_resource_from_dict = ReachV1ProfilesDomainsSpfStatusResource.from_dict(reach_v1_profiles_domains_spf_status_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


