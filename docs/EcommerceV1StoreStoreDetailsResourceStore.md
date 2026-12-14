# EcommerceV1StoreStoreDetailsResourceStore


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Store ID | [optional] 
**company_name** | **str** | Legal company name printed on invoices. | [optional] 
**company_email** | **str** | Store contact email. | [optional] 
**language** | **str** | Store language code. | [optional] 
**company_address** | [**EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress**](EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress.md) |  | [optional] 
**invoice_logo_url** | **str** | Logo URL, or null when the store has none. | [optional] 
**measurement_system** | **str** | Unit system for product weights and dimensions. | [optional] 
**tax_model** | **str** | Whether prices include tax or tax is added at checkout. | [optional] 
**logo_generation_status** | **str** | &#x60;generating&#x60; while a logo is being made for the store; saving a new logo sets &#x60;idle&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_store_details_resource_store import EcommerceV1StoreStoreDetailsResourceStore

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreStoreDetailsResourceStore from a JSON string
ecommerce_v1_store_store_details_resource_store_instance = EcommerceV1StoreStoreDetailsResourceStore.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreStoreDetailsResourceStore.to_json())

# convert the object into a dict
ecommerce_v1_store_store_details_resource_store_dict = ecommerce_v1_store_store_details_resource_store_instance.to_dict()
# create an instance of EcommerceV1StoreStoreDetailsResourceStore from a dict
ecommerce_v1_store_store_details_resource_store_from_dict = EcommerceV1StoreStoreDetailsResourceStore.from_dict(ecommerce_v1_store_store_details_resource_store_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


