# EcommerceV1ShippingRateUpdateRequest

Omitted fields keep their value. Sending any of min_subtotal, max_subtotal, min_weight or max_weight replaces all of the rate's conditions: send every condition the rate should keep.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_id** | **str** | Omit to keep the rate&#39;s provider. &#x60;manual&#x60; for the store&#39;s own rate, or a carrier &#x60;id&#x60; from the shipping providers list. | [optional] 
**name** | **str** | Omit to keep the name. Required when moving a carrier rate to &#x60;manual&#x60;. | [optional] 
**amount** | **int** | New price in the smallest unit of the zone currency. 0 is free shipping. | [optional] 
**min_subtotal** | **int** | Offer the rate from this cart subtotal (inclusive), in the smallest currency unit. 0 or null: no minimum. Use subtotal or weight conditions, not both. | [optional] 
**max_subtotal** | **int** | Offer the rate below this cart subtotal (exclusive), in the smallest currency unit. 0 or null: no maximum. | [optional] 
**min_weight** | **int** | Offer the rate from this total cart weight in grams (inclusive). 0 or null: no minimum. | [optional] 
**max_weight** | **int** | Offer the rate below this total cart weight in grams (exclusive). 0 or null: no maximum. | [optional] 
**preselected** | **bool** | Select this rate by default at checkout. Clears the default from other rates of the zone whose subtotal range overlaps. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_rate_update_request import EcommerceV1ShippingRateUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingRateUpdateRequest from a JSON string
ecommerce_v1_shipping_rate_update_request_instance = EcommerceV1ShippingRateUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingRateUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_shipping_rate_update_request_dict = ecommerce_v1_shipping_rate_update_request_instance.to_dict()
# create an instance of EcommerceV1ShippingRateUpdateRequest from a dict
ecommerce_v1_shipping_rate_update_request_from_dict = EcommerceV1ShippingRateUpdateRequest.from_dict(ecommerce_v1_shipping_rate_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


