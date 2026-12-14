# EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay

The Apple Pay result when this call changed it; null otherwise.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | The Apple Pay preference Stripe now holds; &#x60;unknown&#x60; when Stripe could not confirm it. | [optional] 
**inactive_domains** | **List[str]** | Store domains where Apple Pay does not show yet. Empty when it shows everywhere. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay import EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay from a JSON string
ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay_instance = EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay.to_json())

# convert the object into a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay_dict = ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay_instance.to_dict()
# create an instance of EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay from a dict
ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay_from_dict = EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay.from_dict(ecommerce_v1_payment_provider_payment_provider_update_resource_data_apple_pay_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


