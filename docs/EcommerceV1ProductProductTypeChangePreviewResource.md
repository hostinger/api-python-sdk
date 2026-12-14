# EcommerceV1ProductProductTypeChangePreviewResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The requested type. | [optional] 
**products** | [**List[EcommerceV1ProductProductTypeChangePreviewResourceProductsInner]**](EcommerceV1ProductProductTypeChangePreviewResourceProductsInner.md) | What the change would do to each product. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_product_type_change_preview_resource import EcommerceV1ProductProductTypeChangePreviewResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductTypeChangePreviewResource from a JSON string
ecommerce_v1_product_product_type_change_preview_resource_instance = EcommerceV1ProductProductTypeChangePreviewResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductTypeChangePreviewResource.to_json())

# convert the object into a dict
ecommerce_v1_product_product_type_change_preview_resource_dict = ecommerce_v1_product_product_type_change_preview_resource_instance.to_dict()
# create an instance of EcommerceV1ProductProductTypeChangePreviewResource from a dict
ecommerce_v1_product_product_type_change_preview_resource_from_dict = EcommerceV1ProductProductTypeChangePreviewResource.from_dict(ecommerce_v1_product_product_type_change_preview_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


