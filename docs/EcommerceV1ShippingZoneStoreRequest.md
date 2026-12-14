# EcommerceV1ShippingZoneStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Zone name the store owner sees in the admin. | 
**countries** | [**List[EcommerceV1ShippingZoneZoneCountry]**](EcommerceV1ShippingZoneZoneCountry.md) | Countries the zone ships to. A country or province can belong to only one zone of the store. | 
**price** | **int** | Price of the zone&#39;s first flat rate in the smallest currency unit (e.g. cents). 0 is free shipping. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_zone_store_request import EcommerceV1ShippingZoneStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingZoneStoreRequest from a JSON string
ecommerce_v1_shipping_zone_store_request_instance = EcommerceV1ShippingZoneStoreRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingZoneStoreRequest.to_json())

# convert the object into a dict
ecommerce_v1_shipping_zone_store_request_dict = ecommerce_v1_shipping_zone_store_request_instance.to_dict()
# create an instance of EcommerceV1ShippingZoneStoreRequest from a dict
ecommerce_v1_shipping_zone_store_request_from_dict = EcommerceV1ShippingZoneStoreRequest.from_dict(ecommerce_v1_shipping_zone_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


