# EcommerceV1PaymentProviderPaymentProviderUpdateResourceData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_provider** | [**EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider**](EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider.md) |  | [optional] 
**express_checkout_enabled** | **bool** | Whether Stripe express checkout is on. Null for every other gateway. | [optional] 
**apple_pay** | [**EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay**](EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay.md) |  | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_update_resource_data import EcommerceV1PaymentProviderPaymentProviderUpdateResourceData

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceData from a JSON string
ecommerce_v1_payment_provider_payment_provider_update_resource_data_instance = EcommerceV1PaymentProviderPaymentProviderUpdateResourceData.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PaymentProviderPaymentProviderUpdateResourceData.to_json())

# convert the object into a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_dict = ecommerce_v1_payment_provider_payment_provider_update_resource_data_instance.to_dict()
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceData from a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_from_dict = EcommerceV1PaymentProviderPaymentProviderUpdateResourceData.from_dict(ecommerce_v1_payment_provider_payment_provider_update_resource_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


