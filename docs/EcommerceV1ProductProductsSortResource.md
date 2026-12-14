# EcommerceV1ProductProductsSortResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products_sort** | **str** | The sort now in effect; null means the hand-arranged (custom) order. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_products_sort_resource import EcommerceV1ProductProductsSortResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductsSortResource from a JSON string
ecommerce_v1_product_products_sort_resource_instance = EcommerceV1ProductProductsSortResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductsSortResource.to_json())

# convert the object into a dict
ecommerce_v1_product_products_sort_resource_dict = ecommerce_v1_product_products_sort_resource_instance.to_dict()
# create an instance of EcommerceV1ProductProductsSortResource from a dict
ecommerce_v1_product_products_sort_resource_from_dict = EcommerceV1ProductProductsSortResource.from_dict(ecommerce_v1_product_products_sort_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


