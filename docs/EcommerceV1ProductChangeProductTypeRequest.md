# EcommerceV1ProductChangeProductTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_ids** | **List[str]** | The products to change, up to 10000. | 
**type** | **str** | The type to change the products to. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_change_product_type_request import EcommerceV1ProductChangeProductTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductChangeProductTypeRequest from a JSON string
ecommerce_v1_product_change_product_type_request_instance = EcommerceV1ProductChangeProductTypeRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductChangeProductTypeRequest.to_json())

# convert the object into a dict
ecommerce_v1_product_change_product_type_request_dict = ecommerce_v1_product_change_product_type_request_instance.to_dict()
# create an instance of EcommerceV1ProductChangeProductTypeRequest from a dict
ecommerce_v1_product_change_product_type_request_from_dict = EcommerceV1ProductChangeProductTypeRequest.from_dict(ecommerce_v1_product_change_product_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


