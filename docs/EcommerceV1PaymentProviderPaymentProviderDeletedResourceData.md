# EcommerceV1PaymentProviderPaymentProviderDeletedResourceData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The ID of the removed payment method. | [optional] 
**provider_id** | **str** | The gateway the removed method used. | [optional] 
**title** | **str** | What shoppers saw at checkout for the removed method. | [optional] 
**deleted** | **bool** | Always true. | [optional] 
**store_can_take_payments** | **bool** | Whether another real payment method still shows at checkout. False means the store cannot take money. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_deleted_resource_data import EcommerceV1PaymentProviderPaymentProviderDeletedResourceData

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1PaymentProviderPaymentProviderDeletedResourceData from a JSON string
ecommerce_v1_payment_provider_payment_provider_deleted_resource_data_instance = EcommerceV1PaymentProviderPaymentProviderDeletedResourceData.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1PaymentProviderPaymentProviderDeletedResourceData.to_json())

# convert the object into a dict
ecommerce_v1_payment_provider_payment_provider_deleted_resource_data_dict = ecommerce_v1_payment_provider_payment_provider_deleted_resource_data_instance.to_dict()
# create an instance of EcommerceV1PaymentProviderPaymentProviderDeletedResourceData from a dict
ecommerce_v1_payment_provider_payment_provider_deleted_resource_data_from_dict = EcommerceV1PaymentProviderPaymentProviderDeletedResourceData.from_dict(ecommerce_v1_payment_provider_payment_provider_deleted_resource_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


