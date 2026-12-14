# EcommerceV1InvoiceInvoiceExportResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **str** | The archive ID. | [optional] 
**status** | **str** | &#x60;queued&#x60;: the archive is being prepared. &#x60;already_queued&#x60;: the same range was requested recently and that archive is still on its way; nothing new was queued. | [optional] 
**var_from** | **str** | First day of the range. | [optional] 
**to** | **str** | Last day of the range. | [optional] 
**time_zone** | **str** | The time zone the days were counted in. | [optional] 
**document_count** | **int** | How many invoices the store issued in the range, including cancellation documents. | [optional] 
**link_valid_hours** | **int** | How long the emailed download link works, in hours. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_invoice_invoice_export_resource import EcommerceV1InvoiceInvoiceExportResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1InvoiceInvoiceExportResource from a JSON string
ecommerce_v1_invoice_invoice_export_resource_instance = EcommerceV1InvoiceInvoiceExportResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1InvoiceInvoiceExportResource.to_json())

# convert the object into a dict
ecommerce_v1_invoice_invoice_export_resource_dict = ecommerce_v1_invoice_invoice_export_resource_instance.to_dict()
# create an instance of EcommerceV1InvoiceInvoiceExportResource from a dict
ecommerce_v1_invoice_invoice_export_resource_from_dict = EcommerceV1InvoiceInvoiceExportResource.from_dict(ecommerce_v1_invoice_invoice_export_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


