# hostinger_api.EcommerceStoresApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_store_v1**](EcommerceStoresApi.md#create_store_v1) | **POST** /api/ecommerce/v1/stores | Create store
[**delete_store_v1**](EcommerceStoresApi.md#delete_store_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id} | Delete store
[**get_quick_link_social_profiles_v1**](EcommerceStoresApi.md#get_quick_link_social_profiles_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Get Quick Link social profiles
[**get_store_metadata_v1**](EcommerceStoresApi.md#get_store_metadata_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/metadata | Get store metadata
[**get_stores_v1**](EcommerceStoresApi.md#get_stores_v1) | **GET** /api/ecommerce/v1/stores | Get stores
[**set_store_tax_model_v1**](EcommerceStoresApi.md#set_store_tax_model_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-model | Set store tax model
[**update_quick_link_social_profiles_v1**](EcommerceStoresApi.md#update_quick_link_social_profiles_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Update Quick Link social profiles
[**update_store_settings_v1**](EcommerceStoresApi.md#update_store_settings_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/details | Update store settings
[**update_store_v1**](EcommerceStoresApi.md#update_store_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id} | Update store


# **create_store_v1**
> EcommerceV1StoreStoreCreationResource create_store_v1(ecommerce_v1_store_store_request)

Create store

Create a new store for your account.

A primary sales channel is created alongside the store.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_store_creation_resource import EcommerceV1StoreStoreCreationResource
from hostinger_api.models.ecommerce_v1_store_store_request import EcommerceV1StoreStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    ecommerce_v1_store_store_request = hostinger_api.EcommerceV1StoreStoreRequest() # EcommerceV1StoreStoreRequest | 

    try:
        # Create store
        api_response = api_instance.create_store_v1(ecommerce_v1_store_store_request)
        print("The response of EcommerceStoresApi->create_store_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->create_store_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ecommerce_v1_store_store_request** | [**EcommerceV1StoreStoreRequest**](EcommerceV1StoreStoreRequest.md)|  | 

### Return type

[**EcommerceV1StoreStoreCreationResource**](EcommerceV1StoreStoreCreationResource.md)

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

# **delete_store_v1**
> EcommerceV1StoreStoreDeleteResource delete_store_v1(store_id)

Delete store

Soft-delete a store owned by your account.

The underlying store data is preserved; only the store is marked as deleted.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_store_delete_resource import EcommerceV1StoreStoreDeleteResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to delete.

    try:
        # Delete store
        api_response = api_instance.delete_store_v1(store_id)
        print("The response of EcommerceStoresApi->delete_store_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->delete_store_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to delete. | 

### Return type

[**EcommerceV1StoreStoreDeleteResource**](EcommerceV1StoreStoreDeleteResource.md)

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

# **get_quick_link_social_profiles_v1**
> EcommerceV1StoreSocialProfilesResource get_quick_link_social_profiles_v1(store_id)

Get Quick Link social profiles

Get the public Facebook, Instagram and TikTok profile URLs shown on the store's Quick Link page.
`social_profiles` is null when the store has no Quick Link.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_social_profiles_resource import EcommerceV1StoreSocialProfilesResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Get Quick Link social profiles
        api_response = api_instance.get_quick_link_social_profiles_v1(store_id)
        print("The response of EcommerceStoresApi->get_quick_link_social_profiles_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->get_quick_link_social_profiles_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1StoreSocialProfilesResource**](EcommerceV1StoreSocialProfilesResource.md)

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

# **get_store_metadata_v1**
> EcommerceV1StoreStoreMetadataResource get_store_metadata_v1(store_id)

Get store metadata

Get a store's readiness metadata: whether payment methods and shipping are configured,
plus its default currency. Useful to verify prerequisites before building a storefront.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_store_metadata_resource import EcommerceV1StoreStoreMetadataResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to read metadata for.

    try:
        # Get store metadata
        api_response = api_instance.get_store_metadata_v1(store_id)
        print("The response of EcommerceStoresApi->get_store_metadata_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->get_store_metadata_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to read metadata for. | 

### Return type

[**EcommerceV1StoreStoreMetadataResource**](EcommerceV1StoreStoreMetadataResource.md)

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

# **get_stores_v1**
> EcommerceGetStoresV1200Response get_stores_v1(page=page)

Get stores

Retrieve the stores associated with your account.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_get_stores_v1200_response import EcommerceGetStoresV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    page = 1 # int | Page number (optional)

    try:
        # Get stores
        api_response = api_instance.get_stores_v1(page=page)
        print("The response of EcommerceStoresApi->get_stores_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->get_stores_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional] 

### Return type

[**EcommerceGetStoresV1200Response**](EcommerceGetStoresV1200Response.md)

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

# **set_store_tax_model_v1**
> EcommerceV1StoreStoreDetailsResource set_store_tax_model_v1(store_id, ecommerce_v1_store_tax_model_update_request)

Set store tax model

Set how the store collects tax: `included_in_product_price` (the shopper pays the product price and
the tax is part of it) or `calculated_on_top` (tax is added as a separate line at checkout). It
applies to the rates of the store's tax regions; shoppers outside every region pay no tax either
way. Open checkouts pick up the change when their items, address, discounts or shipping change;
placed orders keep their totals. Returns the store details after the change. 403: delegated access
cannot change the tax model.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_store_details_resource import EcommerceV1StoreStoreDetailsResource
from hostinger_api.models.ecommerce_v1_store_tax_model_update_request import EcommerceV1StoreTaxModelUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_store_tax_model_update_request = hostinger_api.EcommerceV1StoreTaxModelUpdateRequest() # EcommerceV1StoreTaxModelUpdateRequest | 

    try:
        # Set store tax model
        api_response = api_instance.set_store_tax_model_v1(store_id, ecommerce_v1_store_tax_model_update_request)
        print("The response of EcommerceStoresApi->set_store_tax_model_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->set_store_tax_model_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_store_tax_model_update_request** | [**EcommerceV1StoreTaxModelUpdateRequest**](EcommerceV1StoreTaxModelUpdateRequest.md)|  | 

### Return type

[**EcommerceV1StoreStoreDetailsResource**](EcommerceV1StoreStoreDetailsResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_quick_link_social_profiles_v1**
> EcommerceV1StoreSocialProfilesResource update_quick_link_social_profiles_v1(store_id, ecommerce_v1_store_social_profile_update_request)

Update Quick Link social profiles

Add, change or clear the Facebook, Instagram and TikTok links on the store's Quick Link page. Send a
full HTTP or HTTPS profile URL, or null to remove a link; omitted networks keep their links. Returns
all three saved values. 403: the store has no Quick Link, or delegated access cannot change store
details.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_social_profile_update_request import EcommerceV1StoreSocialProfileUpdateRequest
from hostinger_api.models.ecommerce_v1_store_social_profiles_resource import EcommerceV1StoreSocialProfilesResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_store_social_profile_update_request = hostinger_api.EcommerceV1StoreSocialProfileUpdateRequest() # EcommerceV1StoreSocialProfileUpdateRequest | 

    try:
        # Update Quick Link social profiles
        api_response = api_instance.update_quick_link_social_profiles_v1(store_id, ecommerce_v1_store_social_profile_update_request)
        print("The response of EcommerceStoresApi->update_quick_link_social_profiles_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->update_quick_link_social_profiles_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_store_social_profile_update_request** | [**EcommerceV1StoreSocialProfileUpdateRequest**](EcommerceV1StoreSocialProfileUpdateRequest.md)|  | 

### Return type

[**EcommerceV1StoreSocialProfilesResource**](EcommerceV1StoreSocialProfilesResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_store_settings_v1**
> EcommerceV1StoreStoreDetailsResource update_store_settings_v1(store_id, ecommerce_v1_store_details_update_request)

Update store settings

Change the store's legal company name, contact email, language, business address, invoice logo or
measurement system. Send at least one field; omitted fields keep their values. In `company_address`
only the sent fields change, and null clears one. The store name (rename the store instead) and the
store country cannot be changed here. The contact email receives order notifications and is shown to
shoppers. Returns the store details after the change. 400: the logo is not an image on the store
CDN, the email is refused, or the store has no contact email yet and none was sent. 403: delegated
access cannot change store details. Errors return the upstream code in `message`, as
`[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_details_update_request import EcommerceV1StoreDetailsUpdateRequest
from hostinger_api.models.ecommerce_v1_store_store_details_resource import EcommerceV1StoreStoreDetailsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_store_details_update_request = hostinger_api.EcommerceV1StoreDetailsUpdateRequest() # EcommerceV1StoreDetailsUpdateRequest | 

    try:
        # Update store settings
        api_response = api_instance.update_store_settings_v1(store_id, ecommerce_v1_store_details_update_request)
        print("The response of EcommerceStoresApi->update_store_settings_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->update_store_settings_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_store_details_update_request** | [**EcommerceV1StoreDetailsUpdateRequest**](EcommerceV1StoreDetailsUpdateRequest.md)|  | 

### Return type

[**EcommerceV1StoreStoreDetailsResource**](EcommerceV1StoreStoreDetailsResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_store_v1**
> EcommerceV1StoreStoreUpdateResource update_store_v1(store_id, ecommerce_v1_store_update_request)

Update store

Update a store. Only the name can be changed for now: it is trimmed and must be 1-255 characters;
no other store field changes. To change the legal company name or contact details, update the store
details instead. Plans are managed in hPanel only.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_store_store_update_resource import EcommerceV1StoreStoreUpdateResource
from hostinger_api.models.ecommerce_v1_store_update_request import EcommerceV1StoreUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceStoresApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_store_update_request = hostinger_api.EcommerceV1StoreUpdateRequest() # EcommerceV1StoreUpdateRequest | 

    try:
        # Update store
        api_response = api_instance.update_store_v1(store_id, ecommerce_v1_store_update_request)
        print("The response of EcommerceStoresApi->update_store_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceStoresApi->update_store_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_store_update_request** | [**EcommerceV1StoreUpdateRequest**](EcommerceV1StoreUpdateRequest.md)|  | 

### Return type

[**EcommerceV1StoreStoreUpdateResource**](EcommerceV1StoreStoreUpdateResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

