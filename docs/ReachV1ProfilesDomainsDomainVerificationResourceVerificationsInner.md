# ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Verification type. Only &#x60;TXT&#x60; needs action from the customer. | [optional] 
**records** | **List[str]** | For &#x60;TXT&#x60;, the value of the TXT record to add at the root of the domain. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_domain_verification_resource_verifications_inner import ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner from a JSON string
reach_v1_profiles_domains_domain_verification_resource_verifications_inner_instance = ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner.to_json())

# convert the object into a dict
reach_v1_profiles_domains_domain_verification_resource_verifications_inner_dict = reach_v1_profiles_domains_domain_verification_resource_verifications_inner_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner from a dict
reach_v1_profiles_domains_domain_verification_resource_verifications_inner_from_dict = ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner.from_dict(reach_v1_profiles_domains_domain_verification_resource_verifications_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


