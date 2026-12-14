# EcommerceV1ProductSortProductsRequest

Send `sort`, `moves` or both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sort** | **str** | Sort as &#x60;&lt;field&gt;-&lt;asc|desc&gt;&#x60;; bestsellers counts units sold in the last 90 days. The hand-arranged order is kept, and &#x60;custom&#x60; shows it again. | [optional] 
**moves** | [**List[EcommerceV1ProductSortProductsRequestMovesInner]**](EcommerceV1ProductSortProductsRequestMovesInner.md) | Up to 1000 moves, applied in request order to the order currently shown. Moves save the result as the hand-arranged order and switch the list to &#x60;custom&#x60;. IDs not in the list are ignored. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_sort_products_request import EcommerceV1ProductSortProductsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductSortProductsRequest from a JSON string
ecommerce_v1_product_sort_products_request_instance = EcommerceV1ProductSortProductsRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductSortProductsRequest.to_json())

# convert the object into a dict
ecommerce_v1_product_sort_products_request_dict = ecommerce_v1_product_sort_products_request_instance.to_dict()
# create an instance of EcommerceV1ProductSortProductsRequest from a dict
ecommerce_v1_product_sort_products_request_from_dict = EcommerceV1ProductSortProductsRequest.from_dict(ecommerce_v1_product_sort_products_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


