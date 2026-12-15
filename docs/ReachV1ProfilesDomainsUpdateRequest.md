# ReachV1ProfilesDomainsUpdateRequest

Host to send campaigns from, within the connected domain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | The connected domain itself, or one of its subdomains | 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_update_request import ReachV1ProfilesDomainsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsUpdateRequest from a JSON string
reach_v1_profiles_domains_update_request_instance = ReachV1ProfilesDomainsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsUpdateRequest.to_json())

# convert the object into a dict
reach_v1_profiles_domains_update_request_dict = reach_v1_profiles_domains_update_request_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsUpdateRequest from a dict
reach_v1_profiles_domains_update_request_from_dict = ReachV1ProfilesDomainsUpdateRequest.from_dict(reach_v1_profiles_domains_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


