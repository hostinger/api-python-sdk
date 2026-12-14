# EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The Printful catalog product ID. | [optional] 
**title** | **str** | The product title in Printful. | [optional] 
**url** | **str** | Where the owner designs this product in Printful; null when no link is known. | [optional] 
**image** | **str** | The product image URL. | [optional] 
**colors** | [**List[EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInnerColorsInner]**](EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInnerColorsInner.md) | The colors the product comes in. | [optional] 
**sizes** | **List[str]** | The sizes the product comes in. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner import EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner from a JSON string
ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner_instance = EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner.to_json())

# convert the object into a dict
ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner_dict = ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner_instance.to_dict()
# create an instance of EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner from a dict
ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner_from_dict = EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner.from_dict(ecommerce_v1_printful_printful_product_suggestion_list_resource_products_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


