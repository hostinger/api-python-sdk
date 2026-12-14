# EcommerceV1OrderOrderInvoiceResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The invoice ID. | [optional] 
**type** | **str** | &#x60;sale&#x60;, or &#x60;full_cancel&#x60; for a document that cancels the invoice in &#x60;original_invoice_id&#x60;. | [optional] 
**number** | **int** | The invoice&#39;s position in the store&#39;s numbering series. | [optional] 
**display_number** | **str** | The invoice number as printed on the document. | [optional] 
**original_invoice_id** | **str** | The invoice a &#x60;full_cancel&#x60; document cancels; null for a sale. | [optional] 
**issued_at** | **datetime** | When the invoice was issued. | [optional] 
**cancelled_at** | **datetime** | When the invoice was cancelled, or null. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_order_invoice_resource import EcommerceV1OrderOrderInvoiceResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderOrderInvoiceResource from a JSON string
ecommerce_v1_order_order_invoice_resource_instance = EcommerceV1OrderOrderInvoiceResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderOrderInvoiceResource.to_json())

# convert the object into a dict
ecommerce_v1_order_order_invoice_resource_dict = ecommerce_v1_order_order_invoice_resource_instance.to_dict()
# create an instance of EcommerceV1OrderOrderInvoiceResource from a dict
ecommerce_v1_order_order_invoice_resource_from_dict = EcommerceV1OrderOrderInvoiceResource.from_dict(ecommerce_v1_order_order_invoice_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


