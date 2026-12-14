# EcommerceV1ProductSortProductsRequestMovesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Product to move. | 
**after_id** | **str** | Product to place it right after; null moves it to the start, an ID not in the list to the end. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_sort_products_request_moves_inner import EcommerceV1ProductSortProductsRequestMovesInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductSortProductsRequestMovesInner from a JSON string
ecommerce_v1_product_sort_products_request_moves_inner_instance = EcommerceV1ProductSortProductsRequestMovesInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductSortProductsRequestMovesInner.to_json())

# convert the object into a dict
ecommerce_v1_product_sort_products_request_moves_inner_dict = ecommerce_v1_product_sort_products_request_moves_inner_instance.to_dict()
# create an instance of EcommerceV1ProductSortProductsRequestMovesInner from a dict
ecommerce_v1_product_sort_products_request_moves_inner_from_dict = EcommerceV1ProductSortProductsRequestMovesInner.from_dict(ecommerce_v1_product_sort_products_request_moves_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


