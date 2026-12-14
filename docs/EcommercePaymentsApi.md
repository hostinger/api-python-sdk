# hostinger_api.EcommercePaymentsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_a_payment_provider_connect_link_v1**](EcommercePaymentsApi.md#create_a_payment_provider_connect_link_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-providers/{provider_id}/connect-link | Create a payment provider connect link
[**disable_test_payment_method_v1**](EcommercePaymentsApi.md#disable_test_payment_method_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-methods/test | Disable test payment method
[**enable_manual_payment_method_v1**](EcommercePaymentsApi.md#enable_manual_payment_method_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-methods/manual | Enable manual payment method
[**list_store_payment_providers_v1**](EcommercePaymentsApi.md#list_store_payment_providers_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/payment-providers | List store payment providers
[**remove_a_payment_method_v1**](EcommercePaymentsApi.md#remove_a_payment_method_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Remove a payment method
[**update_a_payment_method_v1**](EcommercePaymentsApi.md#update_a_payment_method_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Update a payment method


# **create_a_payment_provider_connect_link_v1**
> EcommerceV1PaymentProviderPaymentProviderConnectLinkResource create_a_payment_provider_connect_link_v1(store_id, provider_id)

Create a payment provider connect link

Create an onboarding link for connecting a payment gateway to the store. Returns the gateway
onboarding URL for the merchant to open and a deep-link into the store admin.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_connect_link_resource import EcommerceV1PaymentProviderPaymentProviderConnectLinkResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to connect the payment provider to.
    provider_id = 'stripe' # str | The ID of the payment gateway to connect, e.g. stripe.

    try:
        # Create a payment provider connect link
        api_response = api_instance.create_a_payment_provider_connect_link_v1(store_id, provider_id)
        print("The response of EcommercePaymentsApi->create_a_payment_provider_connect_link_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->create_a_payment_provider_connect_link_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to connect the payment provider to. | 
 **provider_id** | **str**| The ID of the payment gateway to connect, e.g. stripe. | 

### Return type

[**EcommerceV1PaymentProviderPaymentProviderConnectLinkResource**](EcommerceV1PaymentProviderPaymentProviderConnectLinkResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable_test_payment_method_v1**
> EcommerceV1PaymentTestPaymentResource disable_test_payment_method_v1(store_id)

Disable test payment method

Disable the test payment method so shoppers can no longer place orders without paying. The owner
can enable it again in the store admin. 404 when the store has no test payment method.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_test_payment_resource import EcommerceV1PaymentTestPaymentResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Disable test payment method
        api_response = api_instance.disable_test_payment_method_v1(store_id)
        print("The response of EcommercePaymentsApi->disable_test_payment_method_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->disable_test_payment_method_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1PaymentTestPaymentResource**](EcommerceV1PaymentTestPaymentResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enable_manual_payment_method_v1**
> EcommerceV1PaymentManualPaymentResource enable_manual_payment_method_v1(store_id, ecommerce_v1_payment_enable_manual_payment_request)

Enable manual payment method

Enable a manual payment method so the store can accept orders without an online payment provider.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_enable_manual_payment_request import EcommerceV1PaymentEnableManualPaymentRequest
from hostinger_api.models.ecommerce_v1_payment_manual_payment_resource import EcommerceV1PaymentManualPaymentResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to enable manual payment for.
    ecommerce_v1_payment_enable_manual_payment_request = hostinger_api.EcommerceV1PaymentEnableManualPaymentRequest() # EcommerceV1PaymentEnableManualPaymentRequest | 

    try:
        # Enable manual payment method
        api_response = api_instance.enable_manual_payment_method_v1(store_id, ecommerce_v1_payment_enable_manual_payment_request)
        print("The response of EcommercePaymentsApi->enable_manual_payment_method_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->enable_manual_payment_method_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to enable manual payment for. | 
 **ecommerce_v1_payment_enable_manual_payment_request** | [**EcommerceV1PaymentEnableManualPaymentRequest**](EcommerceV1PaymentEnableManualPaymentRequest.md)|  | 

### Return type

[**EcommerceV1PaymentManualPaymentResource**](EcommerceV1PaymentManualPaymentResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_store_payment_providers_v1**
> EcommerceV1PaymentProviderPaymentProviderListResource list_store_payment_providers_v1(store_id, include_currency_unsupported=include_currency_unsupported)

List store payment providers

List a store's payment providers, split into providers already connected to the store and
gateways available to install. Never exposes gateway credentials, secrets, or configuration.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_list_resource import EcommerceV1PaymentProviderPaymentProviderListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to list payment providers for.
    include_currency_unsupported = true # bool | Include gateways that do not support the store currency in the available list. (optional)

    try:
        # List store payment providers
        api_response = api_instance.list_store_payment_providers_v1(store_id, include_currency_unsupported=include_currency_unsupported)
        print("The response of EcommercePaymentsApi->list_store_payment_providers_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->list_store_payment_providers_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to list payment providers for. | 
 **include_currency_unsupported** | **bool**| Include gateways that do not support the store currency in the available list. | [optional] 

### Return type

[**EcommerceV1PaymentProviderPaymentProviderListResource**](EcommerceV1PaymentProviderPaymentProviderListResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_a_payment_method_v1**
> EcommerceV1PaymentProviderPaymentProviderDeletedResource remove_a_payment_method_v1(store_id, store_payment_provider_id)

Remove a payment method

Remove one of the store's payment methods so shoppers can no longer pay with it. A removed gateway
such as Stripe is disconnected and only the owner can reconnect it; a removed manual method loses
its title and instructions. This cannot be undone. Removing the last method that can take money
returns 409; the test method never counts as one. `store_can_take_payments: false` in the response
means the store can no longer take money. 502: a gateway account status could not be read, so
nothing was removed; retry shortly. Errors return the upstream code in `message`, as
`[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_deleted_resource import EcommerceV1PaymentProviderPaymentProviderDeletedResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    store_payment_provider_id = 'storepp_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list.

    try:
        # Remove a payment method
        api_response = api_instance.remove_a_payment_method_v1(store_id, store_payment_provider_id)
        print("The response of EcommercePaymentsApi->remove_a_payment_method_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->remove_a_payment_method_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **store_payment_provider_id** | **str**| Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | 

### Return type

[**EcommerceV1PaymentProviderPaymentProviderDeletedResource**](EcommerceV1PaymentProviderPaymentProviderDeletedResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_payment_method_v1**
> EcommerceV1PaymentProviderPaymentProviderUpdateResource update_a_payment_method_v1(store_id, store_payment_provider_id, ecommerce_v1_payment_provider_update_request)

Update a payment method

Change settings on one of the store's payment methods. Send only the fields to change. `title`,
`description` and `method_type` apply to manual methods only; `express_checkout_enabled` and
`apple_pay_enabled` apply to Stripe only; any other mix returns 400. Switching express checkout on
also switches Apple Pay on, and Apple Pay cannot be on while express checkout is off (409). Apple
Pay shows only on store domains Apple has verified; sending `apple_pay_enabled: true` again
registers the domains in `apple_pay.inactive_domains` again. It does not switch a method on or off
and cannot change gateway credentials or accounts. 502: Stripe could not complete the payment domain
setup; retry shortly. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_payment_provider_payment_provider_update_resource import EcommerceV1PaymentProviderPaymentProviderUpdateResource
from hostinger_api.models.ecommerce_v1_payment_provider_update_request import EcommerceV1PaymentProviderUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommercePaymentsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    store_payment_provider_id = 'storepp_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list.
    ecommerce_v1_payment_provider_update_request = hostinger_api.EcommerceV1PaymentProviderUpdateRequest() # EcommerceV1PaymentProviderUpdateRequest | 

    try:
        # Update a payment method
        api_response = api_instance.update_a_payment_method_v1(store_id, store_payment_provider_id, ecommerce_v1_payment_provider_update_request)
        print("The response of EcommercePaymentsApi->update_a_payment_method_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommercePaymentsApi->update_a_payment_method_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **store_payment_provider_id** | **str**| Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | 
 **ecommerce_v1_payment_provider_update_request** | [**EcommerceV1PaymentProviderUpdateRequest**](EcommerceV1PaymentProviderUpdateRequest.md)|  | 

### Return type

[**EcommerceV1PaymentProviderPaymentProviderUpdateResource**](EcommerceV1PaymentProviderPaymentProviderUpdateResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

