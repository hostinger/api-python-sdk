# EcommerceV1StoreSocialProfileUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**facebook** | **str** | Full profile URL, or null to remove the link. | [optional] 
**instagram** | **str** | Full profile URL, or null to remove the link. | [optional] 
**tiktok** | **str** | Full profile URL, or null to remove the link. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_social_profile_update_request import EcommerceV1StoreSocialProfileUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreSocialProfileUpdateRequest from a JSON string
ecommerce_v1_store_social_profile_update_request_instance = EcommerceV1StoreSocialProfileUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreSocialProfileUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_store_social_profile_update_request_dict = ecommerce_v1_store_social_profile_update_request_instance.to_dict()
# create an instance of EcommerceV1StoreSocialProfileUpdateRequest from a dict
ecommerce_v1_store_social_profile_update_request_from_dict = EcommerceV1StoreSocialProfileUpdateRequest.from_dict(ecommerce_v1_store_social_profile_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


