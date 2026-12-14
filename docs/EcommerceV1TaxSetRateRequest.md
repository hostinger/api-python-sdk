# EcommerceV1TaxSetRateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The tax name shown to shoppers, such as VAT or GST. | 
**rate** | **float** | The rate as a percentage with at most 3 decimal places; 21 means 21%. | 
**is_applied_to_shipping** | **bool** | Whether the rate is also charged on shipping. Omit to keep the current value (false for a new rate). | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_set_rate_request import EcommerceV1TaxSetRateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxSetRateRequest from a JSON string
ecommerce_v1_tax_set_rate_request_instance = EcommerceV1TaxSetRateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxSetRateRequest.to_json())

# convert the object into a dict
ecommerce_v1_tax_set_rate_request_dict = ecommerce_v1_tax_set_rate_request_instance.to_dict()
# create an instance of EcommerceV1TaxSetRateRequest from a dict
ecommerce_v1_tax_set_rate_request_from_dict = EcommerceV1TaxSetRateRequest.from_dict(ecommerce_v1_tax_set_rate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


