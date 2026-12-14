# EcommerceV1OrderOrderInvoiceListResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[EcommerceV1OrderOrderInvoiceResource]**](EcommerceV1OrderOrderInvoiceResource.md) | The order&#39;s invoices, oldest first. Empty when the order has no invoice yet. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_order_invoice_list_resource import EcommerceV1OrderOrderInvoiceListResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderOrderInvoiceListResource from a JSON string
ecommerce_v1_order_order_invoice_list_resource_instance = EcommerceV1OrderOrderInvoiceListResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderOrderInvoiceListResource.to_json())

# convert the object into a dict
ecommerce_v1_order_order_invoice_list_resource_dict = ecommerce_v1_order_order_invoice_list_resource_instance.to_dict()
# create an instance of EcommerceV1OrderOrderInvoiceListResource from a dict
ecommerce_v1_order_order_invoice_list_resource_from_dict = EcommerceV1OrderOrderInvoiceListResource.from_dict(ecommerce_v1_order_order_invoice_list_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


