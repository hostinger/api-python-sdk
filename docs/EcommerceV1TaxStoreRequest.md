# EcommerceV1TaxStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The region name the store owner sees. | 
**countries** | [**List[EcommerceV1TaxTaxRegionCountry]**](EcommerceV1TaxTaxRegionCountry.md) | The countries in the region, each once. A country or province can be in only one region of the store. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_store_request import EcommerceV1TaxStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxStoreRequest from a JSON string
ecommerce_v1_tax_store_request_instance = EcommerceV1TaxStoreRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxStoreRequest.to_json())

# convert the object into a dict
ecommerce_v1_tax_store_request_dict = ecommerce_v1_tax_store_request_instance.to_dict()
# create an instance of EcommerceV1TaxStoreRequest from a dict
ecommerce_v1_tax_store_request_from_dict = EcommerceV1TaxStoreRequest.from_dict(ecommerce_v1_tax_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


