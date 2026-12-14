# EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider

The payment method after the change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The store payment provider row ID. | [optional] 
**provider_id** | **str** | The payment gateway ID, e.g. stripe or manual. | [optional] 
**title** | **str** | What the shopper sees at checkout, or null. | [optional] 
**description** | **str** | A manual method&#39;s checkout instructions; null for gateways or when unset. | [optional] 
**method_type** | **str** | A manual method&#39;s kind; null for gateways or when unset. | [optional] 
**is_enabled** | **bool** | Whether the owner switched this method on. | [optional] 
**status** | **str** | The connection status; null when it could not be checked. | [optional] 
**status_reason** | **str** | Why the gateway restricted the account; null when it is not restricted. | [optional] 
**setup_status** | **str** | Why setup is pending; null when not applicable or unknown. May reflect a previous check when &#x60;status_stale&#x60; is true. | [optional] 
**status_confirmed_at** | **datetime** | When the gateway last confirmed the account status; null if never. | [optional] 
**status_stale** | **bool** | Whether the last confirmed status is kept because a refresh failed. | [optional] 
**shows_at_checkout** | **bool** | Whether the method shows at checkout. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider import EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider from a JSON string
ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider_instance = EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider.to_json())

# convert the object into a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider_dict = ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider_instance.to_dict()
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider from a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider_from_dict = EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider.from_dict(ecommerce_v1_payment_provider_payment_provider_update_resource_data_payment_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


