# EcommerceV1ProductProductTypeChangeResourceProductsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The product ID. | [optional] 
**type** | **str** | The type now. | [optional] 
**status** | **str** | The status now; &#x60;draft&#x60; means Inactive. | [optional] 
**changed** | **bool** | False when it already had the type. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_product_type_change_resource_products_inner import EcommerceV1ProductProductTypeChangeResourceProductsInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductTypeChangeResourceProductsInner from a JSON string
ecommerce_v1_product_product_type_change_resource_products_inner_instance = EcommerceV1ProductProductTypeChangeResourceProductsInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductTypeChangeResourceProductsInner.to_json())

# convert the object into a dict
ecommerce_v1_product_product_type_change_resource_products_inner_dict = ecommerce_v1_product_product_type_change_resource_products_inner_instance.to_dict()
# create an instance of EcommerceV1ProductProductTypeChangeResourceProductsInner from a dict
ecommerce_v1_product_product_type_change_resource_products_inner_from_dict = EcommerceV1ProductProductTypeChangeResourceProductsInner.from_dict(ecommerce_v1_product_product_type_change_resource_products_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


