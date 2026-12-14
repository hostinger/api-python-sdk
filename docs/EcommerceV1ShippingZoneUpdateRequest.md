# EcommerceV1ShippingZoneUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | New zone name. Omit to keep it. | [optional] 
**countries** | [**List[EcommerceV1ShippingZoneZoneCountry]**](EcommerceV1ShippingZoneZoneCountry.md) | The zone&#39;s full country list. It replaces the current one: a country or province left out stops shipping through this zone. Omit to only rename. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_zone_update_request import EcommerceV1ShippingZoneUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingZoneUpdateRequest from a JSON string
ecommerce_v1_shipping_zone_update_request_instance = EcommerceV1ShippingZoneUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingZoneUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_shipping_zone_update_request_dict = ecommerce_v1_shipping_zone_update_request_instance.to_dict()
# create an instance of EcommerceV1ShippingZoneUpdateRequest from a dict
ecommerce_v1_shipping_zone_update_request_from_dict = EcommerceV1ShippingZoneUpdateRequest.from_dict(ecommerce_v1_shipping_zone_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


