# EcommerceV1TaxTaxRateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The tax rate ID. | [optional] 
**code** | **str** | The tax name shown to shoppers. | [optional] 
**rate** | **float** | The rate as a percentage; 21 means 21%. | [optional] 
**is_applied_to_shipping** | **bool** | Whether the rate is also charged on shipping. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_tax_rate_resource import EcommerceV1TaxTaxRateResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxTaxRateResource from a JSON string
ecommerce_v1_tax_tax_rate_resource_instance = EcommerceV1TaxTaxRateResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxTaxRateResource.to_json())

# convert the object into a dict
ecommerce_v1_tax_tax_rate_resource_dict = ecommerce_v1_tax_tax_rate_resource_instance.to_dict()
# create an instance of EcommerceV1TaxTaxRateResource from a dict
ecommerce_v1_tax_tax_rate_resource_from_dict = EcommerceV1TaxTaxRateResource.from_dict(ecommerce_v1_tax_tax_rate_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


