# hostinger_api.EcommerceIntegrationsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**disconnect_printful_v1**](EcommerceIntegrationsApi.md#disconnect_printful_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Disconnect Printful
[**get_printful_connection_v1**](EcommerceIntegrationsApi.md#get_printful_connection_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Get Printful connection
[**list_printful_product_suggestions_v1**](EcommerceIntegrationsApi.md#list_printful_product_suggestions_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/product-suggestions | List Printful product suggestions
[**sync_products_from_printful_v1**](EcommerceIntegrationsApi.md#sync_products_from_printful_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/integrations/printful/sync | Sync products from Printful


# **disconnect_printful_v1**
> EcommerceV1PrintfulPrintfulDisconnectResource disconnect_printful_v1(store_id)

Disconnect Printful

Disconnect Printful from the store and permanently delete the store's Printful products, so shoppers
can no longer buy them. Orders already placed are kept. Reconnecting in the store admin and syncing
brings back only the products that still exist in Printful. Succeeds with `connected: false` also
when the store was not connected. 403: delegated access cannot disconnect Printful.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_printful_printful_disconnect_resource import EcommerceV1PrintfulPrintfulDisconnectResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceIntegrationsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Disconnect Printful
        api_response = api_instance.disconnect_printful_v1(store_id)
        print("The response of EcommerceIntegrationsApi->disconnect_printful_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceIntegrationsApi->disconnect_printful_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1PrintfulPrintfulDisconnectResource**](EcommerceV1PrintfulPrintfulDisconnectResource.md)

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
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_printful_connection_v1**
> EcommerceV1PrintfulPrintfulConnectionResource get_printful_connection_v1(store_id)

Get Printful connection

Report whether the store is connected to Printful (print on demand) and the product sync status of
each connection. Printful cannot be connected through the API: when `connected` is false, or a
connection has `requires_reauth` true, send the owner `admin_url` to connect or reconnect it in the
store admin, then call this again to confirm. Call it after starting a Printful product sync to see
when the sync finished.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_printful_printful_connection_resource import EcommerceV1PrintfulPrintfulConnectionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceIntegrationsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Get Printful connection
        api_response = api_instance.get_printful_connection_v1(store_id)
        print("The response of EcommerceIntegrationsApi->get_printful_connection_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceIntegrationsApi->get_printful_connection_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1PrintfulPrintfulConnectionResource**](EcommerceV1PrintfulPrintfulConnectionResource.md)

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

# **list_printful_product_suggestions_v1**
> EcommerceV1PrintfulPrintfulProductSuggestionListResource list_printful_product_suggestions_v1(store_id)

List Printful product suggestions

List up to three of Printful's bestselling catalog products, one per category, with their image,
colors and sizes. The list is empty when the store has not connected Printful or Printful cannot be
reached. Products cannot be designed or added through the API: the owner designs them in Printful,
then a Printful product sync brings them into the store.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_printful_printful_product_suggestion_list_resource import EcommerceV1PrintfulPrintfulProductSuggestionListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceIntegrationsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # List Printful product suggestions
        api_response = api_instance.list_printful_product_suggestions_v1(store_id)
        print("The response of EcommerceIntegrationsApi->list_printful_product_suggestions_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceIntegrationsApi->list_printful_product_suggestions_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1PrintfulPrintfulProductSuggestionListResource**](EcommerceV1PrintfulPrintfulProductSuggestionListResource.md)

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

# **sync_products_from_printful_v1**
> EcommerceV1PrintfulPrintfulSyncResource sync_products_from_printful_v1(store_id)

Sync products from Printful

Start a background sync of the products Printful still lists for the store. New products are added
as active until the store reaches its plan's product limit (the rest are skipped), and are skipped
altogether when the plan does not allow print-on-demand products. Changed products are updated, and
variants removed from a listed product are deleted (the product too once no variants are left). It
returns at once; get the Printful connection to see when it finished. 400 `printful_not_connected`:
Printful is not connected. 400 `printful_reauth_required`: Printful rejected the connection; send
the owner `admin_url` from the Printful connection to reconnect it. 409 `printful_sync_in_progress`:
a sync is already running. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_printful_printful_sync_resource import EcommerceV1PrintfulPrintfulSyncResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceIntegrationsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Sync products from Printful
        api_response = api_instance.sync_products_from_printful_v1(store_id)
        print("The response of EcommerceIntegrationsApi->sync_products_from_printful_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceIntegrationsApi->sync_products_from_printful_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1PrintfulPrintfulSyncResource**](EcommerceV1PrintfulPrintfulSyncResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

