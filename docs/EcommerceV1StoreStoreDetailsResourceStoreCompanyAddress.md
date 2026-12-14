# EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress

Business address.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address_1** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**province_code** | **str** |  | [optional] 
**postal_code** | **str** |  | [optional] 
**country_code** | **str** | Lowercase ISO 3166-1 alpha-2 code of the store country. | [optional] 
**phone** | **str** |  | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_store_details_resource_store_company_address import EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress from a JSON string
ecommerce_v1_store_store_details_resource_store_company_address_instance = EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress.to_json())

# convert the object into a dict
ecommerce_v1_store_store_details_resource_store_company_address_dict = ecommerce_v1_store_store_details_resource_store_company_address_instance.to_dict()
# create an instance of EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress from a dict
ecommerce_v1_store_store_details_resource_store_company_address_from_dict = EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress.from_dict(ecommerce_v1_store_store_details_resource_store_company_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


