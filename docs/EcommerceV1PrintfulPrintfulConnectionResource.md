# EcommerceV1PrintfulPrintfulConnectionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** | Whether the store has at least one Printful connection. | [optional] 
**connections** | [**List[EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner]**](EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner.md) | The store&#39;s Printful connections; empty when not connected. | [optional] 
**admin_url** | **str** | The store&#39;s Printful page in the store admin, where the owner connects or disconnects Printful. Relay it as a link to open. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_printful_printful_connection_resource import EcommerceV1PrintfulPrintfulConnectionResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PrintfulPrintfulConnectionResource from a JSON string
ecommerce_v1_printful_printful_connection_resource_instance = EcommerceV1PrintfulPrintfulConnectionResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PrintfulPrintfulConnectionResource.to_json())

# convert the object into a dict
ecommerce_v1_printful_printful_connection_resource_dict = ecommerce_v1_printful_printful_connection_resource_instance.to_dict()
# create an instance of EcommerceV1PrintfulPrintfulConnectionResource from a dict
ecommerce_v1_printful_printful_connection_resource_from_dict = EcommerceV1PrintfulPrintfulConnectionResource.from_dict(ecommerce_v1_printful_printful_connection_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


