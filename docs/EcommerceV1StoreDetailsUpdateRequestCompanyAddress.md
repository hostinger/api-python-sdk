# EcommerceV1StoreDetailsUpdateRequestCompanyAddress

Business address fields to change; omitted fields keep their values, null clears one. The country cannot be changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address_1** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**province_code** | **str** |  | [optional] 
**postal_code** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_details_update_request_company_address import EcommerceV1StoreDetailsUpdateRequestCompanyAddress

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreDetailsUpdateRequestCompanyAddress from a JSON string
ecommerce_v1_store_details_update_request_company_address_instance = EcommerceV1StoreDetailsUpdateRequestCompanyAddress.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreDetailsUpdateRequestCompanyAddress.to_json())

# convert the object into a dict
ecommerce_v1_store_details_update_request_company_address_dict = ecommerce_v1_store_details_update_request_company_address_instance.to_dict()
# create an instance of EcommerceV1StoreDetailsUpdateRequestCompanyAddress from a dict
ecommerce_v1_store_details_update_request_company_address_from_dict = EcommerceV1StoreDetailsUpdateRequestCompanyAddress.from_dict(ecommerce_v1_store_details_update_request_company_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


