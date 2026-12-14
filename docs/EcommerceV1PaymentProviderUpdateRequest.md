# EcommerceV1PaymentProviderUpdateRequest

`title`, `description` and `method_type` apply to manual methods only; `express_checkout_enabled` and `apple_pay_enabled` apply to Stripe only. Send at least one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | The name shoppers see at checkout, such as \&quot;Cash on delivery\&quot;. | [optional] 
**description** | **str** | Instructions shown to shoppers who pick this method, such as bank details. Plain text or simple HTML. | [optional] 
**method_type** | **str** | What kind of offline payment this is. | [optional] 
**express_checkout_enabled** | **bool** | Stripe only. True shows wallet buttons such as Apple Pay and Google Pay at checkout. | [optional] 
**apple_pay_enabled** | **bool** | Stripe only. Offers Apple Pay among the express checkout wallets; needs express checkout on. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_payment_provider_update_request import EcommerceV1PaymentProviderUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PaymentProviderUpdateRequest from a JSON string
ecommerce_v1_payment_provider_update_request_instance = EcommerceV1PaymentProviderUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PaymentProviderUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_payment_provider_update_request_dict = ecommerce_v1_payment_provider_update_request_instance.to_dict()
# create an instance of EcommerceV1PaymentProviderUpdateRequest from a dict
ecommerce_v1_payment_provider_update_request_from_dict = EcommerceV1PaymentProviderUpdateRequest.from_dict(ecommerce_v1_payment_provider_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


