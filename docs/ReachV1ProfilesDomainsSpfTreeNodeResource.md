# ReachV1ProfilesDomainsSpfTreeNodeResource

An SPF record with every `include` and `redirect` expanded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | [optional] 
**record** | **str** | SPF record found on the domain, &#x60;null&#x60; when there is none. | [optional] 
**mechanisms** | [**List[ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner]**](ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner.md) |  | [optional] 
**children** | [**List[ReachV1ProfilesDomainsSpfTreeNodeResource]**](ReachV1ProfilesDomainsSpfTreeNodeResource.md) | Expanded records of the includes and the redirect. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_spf_tree_node_resource import ReachV1ProfilesDomainsSpfTreeNodeResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsSpfTreeNodeResource from a JSON string
reach_v1_profiles_domains_spf_tree_node_resource_instance = ReachV1ProfilesDomainsSpfTreeNodeResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsSpfTreeNodeResource.to_json())

# convert the object into a dict
reach_v1_profiles_domains_spf_tree_node_resource_dict = reach_v1_profiles_domains_spf_tree_node_resource_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsSpfTreeNodeResource from a dict
reach_v1_profiles_domains_spf_tree_node_resource_from_dict = ReachV1ProfilesDomainsSpfTreeNodeResource.from_dict(reach_v1_profiles_domains_spf_tree_node_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


