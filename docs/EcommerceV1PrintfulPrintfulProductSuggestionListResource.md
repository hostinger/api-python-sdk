# EcommerceV1PrintfulPrintfulProductSuggestionListResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | [**List[EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner]**](EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner.md) | The suggested Printful catalog products. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_printful_printful_product_suggestion_list_resource import EcommerceV1PrintfulPrintfulProductSuggestionListResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PrintfulPrintfulProductSuggestionListResource from a JSON string
ecommerce_v1_printful_printful_product_suggestion_list_resource_instance = EcommerceV1PrintfulPrintfulProductSuggestionListResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PrintfulPrintfulProductSuggestionListResource.to_json())

# convert the object into a dict
ecommerce_v1_printful_printful_product_suggestion_list_resource_dict = ecommerce_v1_printful_printful_product_suggestion_list_resource_instance.to_dict()
# create an instance of EcommerceV1PrintfulPrintfulProductSuggestionListResource from a dict
ecommerce_v1_printful_printful_product_suggestion_list_resource_from_dict = EcommerceV1PrintfulPrintfulProductSuggestionListResource.from_dict(ecommerce_v1_printful_printful_product_suggestion_list_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


