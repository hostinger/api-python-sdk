# hostinger_api.AIRouterAPIKeysApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_ai_router_api_key_v1**](AIRouterAPIKeysApi.md#create_ai_router_api_key_v1) | **POST** /api/ai-router/v1/keys | Create AI Router API key
[**delete_ai_router_api_key_v1**](AIRouterAPIKeysApi.md#delete_ai_router_api_key_v1) | **DELETE** /api/ai-router/v1/keys/{keyId} | Delete AI Router API key
[**get_ai_router_api_keys_v1**](AIRouterAPIKeysApi.md#get_ai_router_api_keys_v1) | **GET** /api/ai-router/v1/keys | Get AI Router API keys
[**reveal_ai_router_api_key_v1**](AIRouterAPIKeysApi.md#reveal_ai_router_api_key_v1) | **GET** /api/ai-router/v1/keys/{keyId}/reveal | Reveal AI Router API key
[**rotate_ai_router_api_key_v1**](AIRouterAPIKeysApi.md#rotate_ai_router_api_key_v1) | **POST** /api/ai-router/v1/keys/{keyId}/rotate | Rotate AI Router API key
[**set_ai_router_api_key_limits_v1**](AIRouterAPIKeysApi.md#set_ai_router_api_key_limits_v1) | **PATCH** /api/ai-router/v1/keys/{keyId} | Set AI Router API key limits


# **create_ai_router_api_key_v1**
> AIRouterV1KeyKeySecretResource create_ai_router_api_key_v1(ai_router_v1_key_store_request)

Create AI Router API key

Create a new AI Router API key, optionally with daily and monthly spend caps in credits
(1 credit = $0.01), blocked models and an expiry date.

The response contains the plaintext key in `api_key`. Store it securely: pass it as a Bearer token in
the `Authorization` header of your AI Router requests. The first key of an account becomes its
default key. An account can have up to 256 keys.

Use this endpoint to give an application or teammate its own key to the AI Router.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_key_key_secret_resource import AIRouterV1KeyKeySecretResource
from hostinger_api.models.ai_router_v1_key_store_request import AIRouterV1KeyStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)
    ai_router_v1_key_store_request = hostinger_api.AIRouterV1KeyStoreRequest() # AIRouterV1KeyStoreRequest | 

    try:
        # Create AI Router API key
        api_response = api_instance.create_ai_router_api_key_v1(ai_router_v1_key_store_request)
        print("The response of AIRouterAPIKeysApi->create_ai_router_api_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->create_ai_router_api_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ai_router_v1_key_store_request** | [**AIRouterV1KeyStoreRequest**](AIRouterV1KeyStoreRequest.md)|  | 

### Return type

[**AIRouterV1KeyKeySecretResource**](AIRouterV1KeyKeySecretResource.md)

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

# **delete_ai_router_api_key_v1**
> CommonSuccessEmptyResource delete_ai_router_api_key_v1(key_id)

Delete AI Router API key

Delete a specified AI Router API key.

The key stops working immediately: every request made with it is rejected from then on. This cannot
be undone, and a deleted key cannot be restored. Create a new key if you need access again.

Use this endpoint to revoke a key that is no longer needed or may have leaked.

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
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)
    key_id = 42 # int | AI Router API key ID

    try:
        # Delete AI Router API key
        api_response = api_instance.delete_ai_router_api_key_v1(key_id)
        print("The response of AIRouterAPIKeysApi->delete_ai_router_api_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->delete_ai_router_api_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **int**| AI Router API key ID | 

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
**200** | Success empty response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ai_router_api_keys_v1**
> List[AIRouterV1KeyKeyResource] get_ai_router_api_keys_v1()

Get AI Router API keys

Retrieve all AI Router API keys of your account, newest first, with their spend caps, blocked models
and expiry. Plaintext keys are never included; each key shows a masked version for display.

Use this endpoint to review the keys that can call the AI Router and the limits set on each.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_key_key_resource import AIRouterV1KeyKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)

    try:
        # Get AI Router API keys
        api_response = api_instance.get_ai_router_api_keys_v1()
        print("The response of AIRouterAPIKeysApi->get_ai_router_api_keys_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->get_ai_router_api_keys_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[AIRouterV1KeyKeyResource]**](AIRouterV1KeyKeyResource.md)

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

# **reveal_ai_router_api_key_v1**
> AIRouterV1KeyKeySecretResource reveal_ai_router_api_key_v1(key_id)

Reveal AI Router API key

Retrieve the plaintext value of a specified AI Router API key in `api_key`.

Returns 404 when the key does not exist or its plaintext value is not stored. A key without a stored
plaintext value has `masked_api_key` set to `null` in the key list; rotate it to get a new plaintext value.

Use this endpoint to copy an existing key into another application or integration.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_key_key_secret_resource import AIRouterV1KeyKeySecretResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)
    key_id = 42 # int | AI Router API key ID

    try:
        # Reveal AI Router API key
        api_response = api_instance.reveal_ai_router_api_key_v1(key_id)
        print("The response of AIRouterAPIKeysApi->reveal_ai_router_api_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->reveal_ai_router_api_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **int**| AI Router API key ID | 

### Return type

[**AIRouterV1KeyKeySecretResource**](AIRouterV1KeyKeySecretResource.md)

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

# **rotate_ai_router_api_key_v1**
> AIRouterV1KeyKeySecretResource rotate_ai_router_api_key_v1(key_id)

Rotate AI Router API key

Generate a new plaintext value for a specified AI Router API key, keeping its name, limits and ID.

The current key stops working immediately: every request made with it is rejected from then on. This
cannot be undone, and the old key cannot be restored. The response contains the new plaintext key in
`api_key`; update every application that used the old key.

Use this endpoint to replace a key that may have leaked.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_key_key_secret_resource import AIRouterV1KeyKeySecretResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)
    key_id = 42 # int | AI Router API key ID

    try:
        # Rotate AI Router API key
        api_response = api_instance.rotate_ai_router_api_key_v1(key_id)
        print("The response of AIRouterAPIKeysApi->rotate_ai_router_api_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->rotate_ai_router_api_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **int**| AI Router API key ID | 

### Return type

[**AIRouterV1KeyKeySecretResource**](AIRouterV1KeyKeySecretResource.md)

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

# **set_ai_router_api_key_limits_v1**
> AIRouterV1KeyKeyResource set_ai_router_api_key_limits_v1(key_id, ai_router_v1_key_update_request)

Set AI Router API key limits

Set the limits of a specified AI Router API key: its daily and monthly spend caps in credits
(1 credit = $0.01), blocked models, expiry date, whether it is the default key and whether unsupported
request parameters are stripped.

Only the fields you send are changed. Send `null` to clear a cap, the blocked models or the expiry.
A key's name cannot be changed.

Use this endpoint to cap spending or restrict models on an existing key.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_key_key_resource import AIRouterV1KeyKeyResource
from hostinger_api.models.ai_router_v1_key_update_request import AIRouterV1KeyUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterAPIKeysApi(api_client)
    key_id = 42 # int | AI Router API key ID
    ai_router_v1_key_update_request = hostinger_api.AIRouterV1KeyUpdateRequest() # AIRouterV1KeyUpdateRequest | 

    try:
        # Set AI Router API key limits
        api_response = api_instance.set_ai_router_api_key_limits_v1(key_id, ai_router_v1_key_update_request)
        print("The response of AIRouterAPIKeysApi->set_ai_router_api_key_limits_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterAPIKeysApi->set_ai_router_api_key_limits_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **int**| AI Router API key ID | 
 **ai_router_v1_key_update_request** | [**AIRouterV1KeyUpdateRequest**](AIRouterV1KeyUpdateRequest.md)|  | 

### Return type

[**AIRouterV1KeyKeyResource**](AIRouterV1KeyKeyResource.md)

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
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

