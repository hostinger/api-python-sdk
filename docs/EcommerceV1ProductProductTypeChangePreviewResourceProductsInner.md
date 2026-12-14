# EcommerceV1ProductProductTypeChangePreviewResourceProductsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The product ID. | [optional] 
**title** | **str** | The product name. | [optional] 
**current_type** | **str** | The type now. | [optional] 
**outcome** | **str** | &#x60;convert&#x60; changes it, &#x60;unchanged&#x60; already has the type, &#x60;blocked&#x60; stops the whole change. | [optional] 
**blocked_reasons** | **List[str]** | &#x60;multiple_variants&#x60;: reduce it to one variant before it can be digital. &#x60;free_price&#x60;: give it a price before it can be physical or service. &#x60;unsupported_current_type&#x60;: its type cannot be changed. | [optional] 
**becomes_draft** | **bool** | It becomes Inactive because it turns digital without a file. | [optional] 
**removed_sales_channels** | [**List[EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner]**](EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner.md) | Sales channels it leaves because they do not sell the new type. | [optional] 
**retained_unused_data** | **List[str]** | Data kept but no longer used: &#x60;shipping_details&#x60; (stock, weight, SKU) or &#x60;digital_files&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_product_type_change_preview_resource_products_inner import EcommerceV1ProductProductTypeChangePreviewResourceProductsInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductTypeChangePreviewResourceProductsInner from a JSON string
ecommerce_v1_product_product_type_change_preview_resource_products_inner_instance = EcommerceV1ProductProductTypeChangePreviewResourceProductsInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductTypeChangePreviewResourceProductsInner.to_json())

# convert the object into a dict
ecommerce_v1_product_product_type_change_preview_resource_products_inner_dict = ecommerce_v1_product_product_type_change_preview_resource_products_inner_instance.to_dict()
# create an instance of EcommerceV1ProductProductTypeChangePreviewResourceProductsInner from a dict
ecommerce_v1_product_product_type_change_preview_resource_products_inner_from_dict = EcommerceV1ProductProductTypeChangePreviewResourceProductsInner.from_dict(ecommerce_v1_product_product_type_change_preview_resource_products_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


