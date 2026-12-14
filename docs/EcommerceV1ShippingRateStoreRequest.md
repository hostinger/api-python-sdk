# EcommerceV1ShippingRateStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_id** | **str** | Who delivers: &#x60;manual&#x60; (default) for the store&#39;s own rate, or a carrier &#x60;id&#x60; from the shipping providers list. | [optional] 
**name** | **str** | Name shoppers see at checkout. Required for a &#x60;manual&#x60; rate; a carrier rate takes the carrier&#39;s name. | [optional] 
**amount** | **int** | Price in the smallest unit of the zone currency (e.g. cents). 0 is free shipping. | 
**min_subtotal** | **int** | Offer the rate from this cart subtotal (inclusive), in the smallest currency unit. 0 or null: no minimum. Use subtotal or weight conditions, not both. | [optional] 
**max_subtotal** | **int** | Offer the rate below this cart subtotal (exclusive), in the smallest currency unit. 0 or null: no maximum. | [optional] 
**min_weight** | **int** | Offer the rate from this total cart weight in grams (inclusive). 0 or null: no minimum. | [optional] 
**max_weight** | **int** | Offer the rate below this total cart weight in grams (exclusive). 0 or null: no maximum. | [optional] 
**preselected** | **bool** | Select this rate by default at checkout. Clears the default from other rates of the zone whose subtotal range overlaps. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_rate_store_request import EcommerceV1ShippingRateStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingRateStoreRequest from a JSON string
ecommerce_v1_shipping_rate_store_request_instance = EcommerceV1ShippingRateStoreRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingRateStoreRequest.to_json())

# convert the object into a dict
ecommerce_v1_shipping_rate_store_request_dict = ecommerce_v1_shipping_rate_store_request_instance.to_dict()
# create an instance of EcommerceV1ShippingRateStoreRequest from a dict
ecommerce_v1_shipping_rate_store_request_from_dict = EcommerceV1ShippingRateStoreRequest.from_dict(ecommerce_v1_shipping_rate_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


