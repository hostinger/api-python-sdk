# EcommerceV1InvoiceExportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **str** | First day of the range, YYYY-MM-DD, inclusive. The range spans at most 366 days. | 
**to** | **str** | Last day of the range, YYYY-MM-DD, inclusive. | 
**time_zone** | **str** | IANA time zone the days are counted in. Defaults to the store&#39;s time zone, then UTC. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_invoice_export_request import EcommerceV1InvoiceExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1InvoiceExportRequest from a JSON string
ecommerce_v1_invoice_export_request_instance = EcommerceV1InvoiceExportRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1InvoiceExportRequest.to_json())

# convert the object into a dict
ecommerce_v1_invoice_export_request_dict = ecommerce_v1_invoice_export_request_instance.to_dict()
# create an instance of EcommerceV1InvoiceExportRequest from a dict
ecommerce_v1_invoice_export_request_from_dict = EcommerceV1InvoiceExportRequest.from_dict(ecommerce_v1_invoice_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


