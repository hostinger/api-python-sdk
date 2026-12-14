# EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The Printful connection ID. | [optional] 
**printful_store_name** | **str** | The name of the connected store in Printful. | [optional] 
**sync_status** | **str** | &#x60;idle&#x60;: never synced. &#x60;in_progress&#x60;: a sync is running. &#x60;synced&#x60;: the last sync finished. &#x60;failed&#x60;: the last sync stopped; start a sync again. | [optional] 
**last_synced_at** | **datetime** | When the last sync finished; null if it never finished. | [optional] 
**requires_reauth** | **bool** | Whether Printful rejected the connection: product syncs and new Printful orders fail until the owner reconnects Printful at &#x60;admin_url&#x60;. Products and orders are kept meanwhile. | [optional] 
**reauth_reason** | **str** | Why Printful rejected the connection; null unless &#x60;requires_reauth&#x60; is true. &#x60;refresh_token_invalid&#x60;: Printful revoked the authorization. &#x60;store_not_found&#x60;: the Printful store was removed or is no longer valid. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_printful_printful_connection_resource_connections_inner import EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner from a JSON string
ecommerce_v1_printful_printful_connection_resource_connections_inner_instance = EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner.to_json())

# convert the object into a dict
ecommerce_v1_printful_printful_connection_resource_connections_inner_dict = ecommerce_v1_printful_printful_connection_resource_connections_inner_instance.to_dict()
# create an instance of EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner from a dict
ecommerce_v1_printful_printful_connection_resource_connections_inner_from_dict = EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner.from_dict(ecommerce_v1_printful_printful_connection_resource_connections_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


