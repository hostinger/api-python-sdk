# EcommerceV1ShippingZoneZoneCountry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | ISO 3166-1 alpha-2 country code. | 
**provinces** | **List[str]** | ISO 3166-2 province codes, e.g. &#x60;ca-bc&#x60;. Only US, CA, AU, BR and IN take provinces; omit or send [] to cover the whole country. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_zone_zone_country import EcommerceV1ShippingZoneZoneCountry

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingZoneZoneCountry from a JSON string
ecommerce_v1_shipping_zone_zone_country_instance = EcommerceV1ShippingZoneZoneCountry.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingZoneZoneCountry.to_json())

# convert the object into a dict
ecommerce_v1_shipping_zone_zone_country_dict = ecommerce_v1_shipping_zone_zone_country_instance.to_dict()
# create an instance of EcommerceV1ShippingZoneZoneCountry from a dict
ecommerce_v1_shipping_zone_zone_country_from_dict = EcommerceV1ShippingZoneZoneCountry.from_dict(ecommerce_v1_shipping_zone_zone_country_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


