# hostinger_api.EcommerceShippingApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_a_shipping_rate_v1**](EcommerceShippingApi.md#create_a_shipping_rate_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates | Create a shipping rate
[**create_a_shipping_zone_v1**](EcommerceShippingApi.md#create_a_shipping_zone_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones | Create a shipping zone
[**delete_a_shipping_rate_v1**](EcommerceShippingApi.md#delete_a_shipping_rate_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Delete a shipping rate
[**delete_a_shipping_zone_v1**](EcommerceShippingApi.md#delete_a_shipping_zone_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Delete a shipping zone
[**list_shipping_providers_v1**](EcommerceShippingApi.md#list_shipping_providers_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/providers | List shipping providers
[**list_shipping_zones_v1**](EcommerceShippingApi.md#list_shipping_zones_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/zones | List shipping zones
[**set_store_shipping_v1**](EcommerceShippingApi.md#set_store_shipping_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping | Set store shipping
[**update_a_shipping_rate_v1**](EcommerceShippingApi.md#update_a_shipping_rate_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Update a shipping rate
[**update_a_shipping_zone_v1**](EcommerceShippingApi.md#update_a_shipping_zone_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Update a shipping zone


# **create_a_shipping_rate_v1**
> EcommerceV1ShippingRateRateCreationResource create_a_shipping_rate_v1(store_id, zone_id, ecommerce_v1_shipping_rate_store_request)

Create a shipping rate

Add a flat shipping rate to a shipping zone. Shoppers in the zone's countries can pick it at
checkout. Amounts are in the smallest unit of the zone currency and weights in grams. Limit the rate
to a cart subtotal range or a cart weight range, not both. `preselected: true` makes it the default
and clears the default from other rates whose subtotal range overlaps. Carrier rates use a
`provider_id` from the shipping providers list; prices calculated by a carrier at checkout are not
supported. 400 codes: shipping_rate_provider_unavailable. 404: shipping_zone_not_found. 409:
shipping_rate_limit_reached (a zone holds at most 25 rates). Errors return the upstream code in
`message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_rate_rate_creation_resource import EcommerceV1ShippingRateRateCreationResource
from hostinger_api.models.ecommerce_v1_shipping_rate_store_request import EcommerceV1ShippingRateStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    zone_id = 'reg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping zone ID from the shipping zones list.
    ecommerce_v1_shipping_rate_store_request = hostinger_api.EcommerceV1ShippingRateStoreRequest() # EcommerceV1ShippingRateStoreRequest | 

    try:
        # Create a shipping rate
        api_response = api_instance.create_a_shipping_rate_v1(store_id, zone_id, ecommerce_v1_shipping_rate_store_request)
        print("The response of EcommerceShippingApi->create_a_shipping_rate_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->create_a_shipping_rate_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **zone_id** | **str**| Shipping zone ID from the shipping zones list. | 
 **ecommerce_v1_shipping_rate_store_request** | [**EcommerceV1ShippingRateStoreRequest**](EcommerceV1ShippingRateStoreRequest.md)|  | 

### Return type

[**EcommerceV1ShippingRateRateCreationResource**](EcommerceV1ShippingRateRateCreationResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_shipping_zone_v1**
> EcommerceV1ShippingZoneZoneCreationResource create_a_shipping_zone_v1(store_id, ecommerce_v1_shipping_zone_store_request)

Create a shipping zone

Create a shipping zone for countries or provinces no zone of the store covers yet, with one flat
rate at `price` charged in the store's default currency. Omit `provinces` to cover the whole
country. Other zones are not changed. A country or province can belong to only one zone: one already
covered returns 409 shipping_zone_country_taken and nothing is created; list the shipping zones to
see which zone covers it. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_zone_store_request import EcommerceV1ShippingZoneStoreRequest
from hostinger_api.models.ecommerce_v1_shipping_zone_zone_creation_resource import EcommerceV1ShippingZoneZoneCreationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_shipping_zone_store_request = hostinger_api.EcommerceV1ShippingZoneStoreRequest() # EcommerceV1ShippingZoneStoreRequest | 

    try:
        # Create a shipping zone
        api_response = api_instance.create_a_shipping_zone_v1(store_id, ecommerce_v1_shipping_zone_store_request)
        print("The response of EcommerceShippingApi->create_a_shipping_zone_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->create_a_shipping_zone_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_shipping_zone_store_request** | [**EcommerceV1ShippingZoneStoreRequest**](EcommerceV1ShippingZoneStoreRequest.md)|  | 

### Return type

[**EcommerceV1ShippingZoneZoneCreationResource**](EcommerceV1ShippingZoneZoneCreationResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_a_shipping_rate_v1**
> CommonSuccessEmptyResource delete_a_shipping_rate_v1(store_id, zone_id, rate_id)

Delete a shipping rate

Remove a rate from a shipping zone so shoppers can no longer pick it at checkout; placed orders keep
their shipping. The removal is permanent. A zone must keep at least one rate: removing its last rate
returns 409 shipping_rate_last, so create the replacement rate first. 409
shipping_rate_provider_managed: the rate belongs to a provider changed only in the store admin.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    zone_id = 'reg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping zone ID from the shipping zones list.
    rate_id = 'so_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping rate ID from the zone `rates` in the shipping zones list.

    try:
        # Delete a shipping rate
        api_response = api_instance.delete_a_shipping_rate_v1(store_id, zone_id, rate_id)
        print("The response of EcommerceShippingApi->delete_a_shipping_rate_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->delete_a_shipping_rate_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **zone_id** | **str**| Shipping zone ID from the shipping zones list. | 
 **rate_id** | **str**| Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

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

# **delete_a_shipping_zone_v1**
> CommonSuccessEmptyResource delete_a_shipping_zone_v1(store_id, zone_id)

Delete a shipping zone

Delete a shipping zone together with all of its rates; they cannot be restored. Shoppers in its
countries can no longer check out unless another zone covers them. Placed orders keep their
shipping. The store's last zone cannot be deleted (409 shipping_zone_last). Deleting an already
deleted zone succeeds. To stop shipping to only some countries, update the zone instead. Errors
return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    zone_id = 'reg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping zone ID from the shipping zones list.

    try:
        # Delete a shipping zone
        api_response = api_instance.delete_a_shipping_zone_v1(store_id, zone_id)
        print("The response of EcommerceShippingApi->delete_a_shipping_zone_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->delete_a_shipping_zone_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **zone_id** | **str**| Shipping zone ID from the shipping zones list. | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_shipping_providers_v1**
> EcommerceV1ShippingProviderProviderListResource list_shipping_providers_v1(store_id)

List shipping providers

List who can deliver a shipping rate of this store: `manual` (the store's own rate) and the carriers
available for the store's country, e.g. Omniva or LP Express. Pass an `id` as `provider_id` when
creating or updating a shipping rate. Connecting a carrier account is done in the store admin.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_provider_provider_list_resource import EcommerceV1ShippingProviderProviderListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # List shipping providers
        api_response = api_instance.list_shipping_providers_v1(store_id)
        print("The response of EcommerceShippingApi->list_shipping_providers_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->list_shipping_providers_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1ShippingProviderProviderListResource**](EcommerceV1ShippingProviderProviderListResource.md)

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

# **list_shipping_zones_v1**
> EcommerceListShippingZonesV1200Response list_shipping_zones_v1(store_id, page=page)

List shipping zones

List the store's shipping zones, oldest first: the countries each ships to and its rates with price,
subtotal and weight conditions and default selection. Use it to see where the store ships and at
what cost, and to get zone and rate IDs. A rate with a non-null `managed_by` from a provider the
shipping providers list does not return is changed only in the store admin. Amounts are in the
smallest currency unit.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_list_shipping_zones_v1200_response import EcommerceListShippingZonesV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    page = 1 # int | Page number (optional)

    try:
        # List shipping zones
        api_response = api_instance.list_shipping_zones_v1(store_id, page=page)
        print("The response of EcommerceShippingApi->list_shipping_zones_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->list_shipping_zones_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **page** | **int**| Page number | [optional] 

### Return type

[**EcommerceListShippingZonesV1200Response**](EcommerceListShippingZonesV1200Response.md)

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

# **set_store_shipping_v1**
> EcommerceV1ShippingShippingResource set_store_shipping_v1(store_id, ecommerce_v1_shipping_set_shipping_request)

Set store shipping

Set the flat-rate shipping price for a store, creating the shipping zone if it does not exist yet.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_set_shipping_request import EcommerceV1ShippingSetShippingRequest
from hostinger_api.models.ecommerce_v1_shipping_shipping_resource import EcommerceV1ShippingShippingResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to configure shipping for.
    ecommerce_v1_shipping_set_shipping_request = hostinger_api.EcommerceV1ShippingSetShippingRequest() # EcommerceV1ShippingSetShippingRequest | 

    try:
        # Set store shipping
        api_response = api_instance.set_store_shipping_v1(store_id, ecommerce_v1_shipping_set_shipping_request)
        print("The response of EcommerceShippingApi->set_store_shipping_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->set_store_shipping_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to configure shipping for. | 
 **ecommerce_v1_shipping_set_shipping_request** | [**EcommerceV1ShippingSetShippingRequest**](EcommerceV1ShippingSetShippingRequest.md)|  | 

### Return type

[**EcommerceV1ShippingShippingResource**](EcommerceV1ShippingShippingResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_shipping_rate_v1**
> EcommerceV1ShippingRateRateResponseResource update_a_shipping_rate_v1(store_id, zone_id, rate_id, ecommerce_v1_shipping_rate_update_request)

Update a shipping rate

Change a rate of a shipping zone. Omitted fields keep their value. The subtotal and weight
conditions are replaced as a whole when any of them is sent: send every condition the rate should
keep, because an omitted one is removed and the rate is then offered to more carts. Amounts are in
the smallest currency unit, weights in grams. 400 codes: shipping_rate_provider_unavailable,
shipping_rate_name_required (moving a carrier rate to `manual` without a name). 404:
shipping_zone_not_found, shipping_rate_not_found. 409: shipping_rate_provider_managed (the rate
belongs to a provider changed only in the store admin). Errors return the upstream code in
`message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_rate_rate_response_resource import EcommerceV1ShippingRateRateResponseResource
from hostinger_api.models.ecommerce_v1_shipping_rate_update_request import EcommerceV1ShippingRateUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    zone_id = 'reg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping zone ID from the shipping zones list.
    rate_id = 'so_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping rate ID from the zone `rates` in the shipping zones list.
    ecommerce_v1_shipping_rate_update_request = hostinger_api.EcommerceV1ShippingRateUpdateRequest() # EcommerceV1ShippingRateUpdateRequest | 

    try:
        # Update a shipping rate
        api_response = api_instance.update_a_shipping_rate_v1(store_id, zone_id, rate_id, ecommerce_v1_shipping_rate_update_request)
        print("The response of EcommerceShippingApi->update_a_shipping_rate_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->update_a_shipping_rate_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **zone_id** | **str**| Shipping zone ID from the shipping zones list. | 
 **rate_id** | **str**| Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | 
 **ecommerce_v1_shipping_rate_update_request** | [**EcommerceV1ShippingRateUpdateRequest**](EcommerceV1ShippingRateUpdateRequest.md)|  | 

### Return type

[**EcommerceV1ShippingRateRateResponseResource**](EcommerceV1ShippingRateRateResponseResource.md)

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
**403** | Error response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_shipping_zone_v1**
> EcommerceV1ShippingZoneZoneResponseResource update_a_shipping_zone_v1(store_id, zone_id, ecommerce_v1_shipping_zone_update_request)

Update a shipping zone

Rename a shipping zone, replace its countries, or both; its rates stay unchanged. `countries`
replaces the zone's whole list: a country or province left out stops shipping through this zone, and
shoppers there can no longer check out unless another zone covers it. Send the zone's current
countries with the change applied. A country or province another zone covers returns 409
shipping_zone_country_taken and nothing changes; remove it from that zone first. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_shipping_zone_update_request import EcommerceV1ShippingZoneUpdateRequest
from hostinger_api.models.ecommerce_v1_shipping_zone_zone_response_resource import EcommerceV1ShippingZoneZoneResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceShippingApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    zone_id = 'reg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Shipping zone ID from the shipping zones list.
    ecommerce_v1_shipping_zone_update_request = hostinger_api.EcommerceV1ShippingZoneUpdateRequest() # EcommerceV1ShippingZoneUpdateRequest | 

    try:
        # Update a shipping zone
        api_response = api_instance.update_a_shipping_zone_v1(store_id, zone_id, ecommerce_v1_shipping_zone_update_request)
        print("The response of EcommerceShippingApi->update_a_shipping_zone_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceShippingApi->update_a_shipping_zone_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **zone_id** | **str**| Shipping zone ID from the shipping zones list. | 
 **ecommerce_v1_shipping_zone_update_request** | [**EcommerceV1ShippingZoneUpdateRequest**](EcommerceV1ShippingZoneUpdateRequest.md)|  | 

### Return type

[**EcommerceV1ShippingZoneZoneResponseResource**](EcommerceV1ShippingZoneZoneResponseResource.md)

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
**403** | Error response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

