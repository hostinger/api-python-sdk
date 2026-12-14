# EcommerceV1ProductProductTypeChangeResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The requested type. | [optional] 
**products** | [**List[EcommerceV1ProductProductTypeChangeResourceProductsInner]**](EcommerceV1ProductProductTypeChangeResourceProductsInner.md) | Each product after the change. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_product_type_change_resource import EcommerceV1ProductProductTypeChangeResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductTypeChangeResource from a JSON string
ecommerce_v1_product_product_type_change_resource_instance = EcommerceV1ProductProductTypeChangeResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductTypeChangeResource.to_json())

# convert the object into a dict
ecommerce_v1_product_product_type_change_resource_dict = ecommerce_v1_product_product_type_change_resource_instance.to_dict()
# create an instance of EcommerceV1ProductProductTypeChangeResource from a dict
ecommerce_v1_product_product_type_change_resource_from_dict = EcommerceV1ProductProductTypeChangeResource.from_dict(ecommerce_v1_product_product_type_change_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


