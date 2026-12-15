# ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**qualifier** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**value** | **str** |  | [optional] 
**is_macro** | **bool** |  | [optional] 
**is_dns_lookup** | **bool** | Whether the mechanism counts toward &#x60;lookup_limit&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner import ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner from a JSON string
reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner_instance = ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner.to_json())

# convert the object into a dict
reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner_dict = reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner from a dict
reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner_from_dict = ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner.from_dict(reach_v1_profiles_domains_spf_tree_node_resource_mechanisms_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


