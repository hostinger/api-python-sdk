# EcommerceV1StoreTaxModelUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_model** | **str** | &#x60;included_in_product_price&#x60;: the tax is part of the product price. &#x60;calculated_on_top&#x60;: tax is added as a separate line at checkout. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_tax_model_update_request import EcommerceV1StoreTaxModelUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreTaxModelUpdateRequest from a JSON string
ecommerce_v1_store_tax_model_update_request_instance = EcommerceV1StoreTaxModelUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreTaxModelUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_store_tax_model_update_request_dict = ecommerce_v1_store_tax_model_update_request_instance.to_dict()
# create an instance of EcommerceV1StoreTaxModelUpdateRequest from a dict
ecommerce_v1_store_tax_model_update_request_from_dict = EcommerceV1StoreTaxModelUpdateRequest.from_dict(ecommerce_v1_store_tax_model_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


