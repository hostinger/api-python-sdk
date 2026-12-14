# EcommerceV1TaxTaxRegionCountryResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | Lowercase ISO 3166-1 alpha-2 country code. | [optional] 
**provinces** | **List[str]** | Province codes prefixed with the country code, e.g. &#x60;us-ca&#x60;; empty when the country is taxed as one unit. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_tax_region_country_resource import EcommerceV1TaxTaxRegionCountryResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxTaxRegionCountryResource from a JSON string
ecommerce_v1_tax_tax_region_country_resource_instance = EcommerceV1TaxTaxRegionCountryResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxTaxRegionCountryResource.to_json())

# convert the object into a dict
ecommerce_v1_tax_tax_region_country_resource_dict = ecommerce_v1_tax_tax_region_country_resource_instance.to_dict()
# create an instance of EcommerceV1TaxTaxRegionCountryResource from a dict
ecommerce_v1_tax_tax_region_country_resource_from_dict = EcommerceV1TaxTaxRegionCountryResource.from_dict(ecommerce_v1_tax_tax_region_country_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


