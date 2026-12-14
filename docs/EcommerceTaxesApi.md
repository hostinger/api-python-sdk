# hostinger_api.EcommerceTaxesApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_a_tax_region_v1**](EcommerceTaxesApi.md#create_a_tax_region_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/tax-regions | Create a tax region
[**delete_a_tax_region_v1**](EcommerceTaxesApi.md#delete_a_tax_region_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Delete a tax region
[**list_tax_region_countries_v1**](EcommerceTaxesApi.md#list_tax_region_countries_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions/countries | List tax region countries
[**list_tax_regions_v1**](EcommerceTaxesApi.md#list_tax_regions_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions | List tax regions
[**set_a_tax_region_rate_v1**](EcommerceTaxesApi.md#set_a_tax_region_rate_v1) | **PUT** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id}/tax-rate | Set a tax region rate
[**update_a_tax_region_v1**](EcommerceTaxesApi.md#update_a_tax_region_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Update a tax region


# **create_a_tax_region_v1**
> EcommerceV1TaxTaxRegionCreationResource create_a_tax_region_v1(store_id, ecommerce_v1_tax_store_request)

Create a tax region

Create a tax region for countries no other region of the store covers, with codes from the tax
region countries list. The region charges no tax until its rate is set. 400: a country not allowed
in tax regions (tax_region_country_not_allowed), or a country or province already in another region.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_tax_store_request import EcommerceV1TaxStoreRequest
from hostinger_api.models.ecommerce_v1_tax_tax_region_creation_resource import EcommerceV1TaxTaxRegionCreationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_tax_store_request = hostinger_api.EcommerceV1TaxStoreRequest() # EcommerceV1TaxStoreRequest | 

    try:
        # Create a tax region
        api_response = api_instance.create_a_tax_region_v1(store_id, ecommerce_v1_tax_store_request)
        print("The response of EcommerceTaxesApi->create_a_tax_region_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->create_a_tax_region_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_tax_store_request** | [**EcommerceV1TaxStoreRequest**](EcommerceV1TaxStoreRequest.md)|  | 

### Return type

[**EcommerceV1TaxTaxRegionCreationResource**](EcommerceV1TaxTaxRegionCreationResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_a_tax_region_v1**
> CommonSuccessEmptyResource delete_a_tax_region_v1(store_id, tax_region_id)

Delete a tax region

Delete a tax region and its rate; it cannot be restored. Open checkouts from its countries stop
being taxed until another region covers them. Placed orders keep their tax.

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
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    tax_region_id = 'txreg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Tax region ID from the tax regions list.

    try:
        # Delete a tax region
        api_response = api_instance.delete_a_tax_region_v1(store_id, tax_region_id)
        print("The response of EcommerceTaxesApi->delete_a_tax_region_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->delete_a_tax_region_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **tax_region_id** | **str**| Tax region ID from the tax regions list. | 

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
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_tax_region_countries_v1**
> EcommerceV1TaxTaxRegionCountryListResource list_tax_region_countries_v1(store_id)

List tax region countries

List the countries a tax region can contain, each with the province codes to send for it. For a
country with a non-empty `provinces` list send the province codes the region covers; otherwise send
`provinces: []`. The list does not exclude countries another region already covers.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_tax_tax_region_country_list_resource import EcommerceV1TaxTaxRegionCountryListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # List tax region countries
        api_response = api_instance.list_tax_region_countries_v1(store_id)
        print("The response of EcommerceTaxesApi->list_tax_region_countries_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->list_tax_region_countries_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1TaxTaxRegionCountryListResource**](EcommerceV1TaxTaxRegionCountryListResource.md)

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

# **list_tax_regions_v1**
> EcommerceV1TaxTaxRegionListResource list_tax_regions_v1(store_id)

List tax regions

List all of the store's tax regions. A tax region is a named group of countries, or of provinces
such as `us-ca`, that share one tax rate; a shopper is taxed by the region covering their billing
country, and shoppers outside every region pay no tax. Each region returns its countries and
`tax_rates` (empty when no rate is set). A country or province belongs to at most one region.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_tax_tax_region_list_resource import EcommerceV1TaxTaxRegionListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # List tax regions
        api_response = api_instance.list_tax_regions_v1(store_id)
        print("The response of EcommerceTaxesApi->list_tax_regions_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->list_tax_regions_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1TaxTaxRegionListResource**](EcommerceV1TaxTaxRegionListResource.md)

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

# **set_a_tax_region_rate_v1**
> EcommerceV1TaxTaxRegionResponseResource set_a_tax_region_rate_v1(store_id, tax_region_id, ecommerce_v1_tax_set_rate_request)

Set a tax region rate

Set the rate shoppers from a tax region pay. A region has one rate: this creates it when the region
has none and otherwise replaces its code and rate. Open checkouts pick up the new rate when their
items, address, discounts or shipping change; placed orders keep their tax. To stop charging tax in
a region, delete it. 409 tax_region_has_multiple_tax_rates: the region already has more than one
rate; delete and recreate it. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_tax_set_rate_request import EcommerceV1TaxSetRateRequest
from hostinger_api.models.ecommerce_v1_tax_tax_region_response_resource import EcommerceV1TaxTaxRegionResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    tax_region_id = 'txreg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Tax region ID from the tax regions list.
    ecommerce_v1_tax_set_rate_request = hostinger_api.EcommerceV1TaxSetRateRequest() # EcommerceV1TaxSetRateRequest | 

    try:
        # Set a tax region rate
        api_response = api_instance.set_a_tax_region_rate_v1(store_id, tax_region_id, ecommerce_v1_tax_set_rate_request)
        print("The response of EcommerceTaxesApi->set_a_tax_region_rate_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->set_a_tax_region_rate_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **tax_region_id** | **str**| Tax region ID from the tax regions list. | 
 **ecommerce_v1_tax_set_rate_request** | [**EcommerceV1TaxSetRateRequest**](EcommerceV1TaxSetRateRequest.md)|  | 

### Return type

[**EcommerceV1TaxTaxRegionResponseResource**](EcommerceV1TaxTaxRegionResponseResource.md)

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

# **update_a_tax_region_v1**
> EcommerceV1TaxTaxRegionResponseResource update_a_tax_region_v1(store_id, tax_region_id, ecommerce_v1_tax_update_request)

Update a tax region

Rename a tax region and replace its countries. `countries` replaces the saved list: a country or
province left out is removed from the region and its shoppers stop paying tax until another region
covers it. Read the region first and send its full list with the change applied. The region's tax
rate is kept. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_tax_tax_region_response_resource import EcommerceV1TaxTaxRegionResponseResource
from hostinger_api.models.ecommerce_v1_tax_update_request import EcommerceV1TaxUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceTaxesApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    tax_region_id = 'txreg_01K4A6J01SV40DT2NJM1H4CEV8' # str | Tax region ID from the tax regions list.
    ecommerce_v1_tax_update_request = hostinger_api.EcommerceV1TaxUpdateRequest() # EcommerceV1TaxUpdateRequest | 

    try:
        # Update a tax region
        api_response = api_instance.update_a_tax_region_v1(store_id, tax_region_id, ecommerce_v1_tax_update_request)
        print("The response of EcommerceTaxesApi->update_a_tax_region_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceTaxesApi->update_a_tax_region_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **tax_region_id** | **str**| Tax region ID from the tax regions list. | 
 **ecommerce_v1_tax_update_request** | [**EcommerceV1TaxUpdateRequest**](EcommerceV1TaxUpdateRequest.md)|  | 

### Return type

[**EcommerceV1TaxTaxRegionResponseResource**](EcommerceV1TaxTaxRegionResponseResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

