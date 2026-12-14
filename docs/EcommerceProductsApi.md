# hostinger_api.EcommerceProductsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**change_product_type_v1**](EcommerceProductsApi.md#change_product_type_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type | Change product type
[**create_a_product_image_upload_urlv1**](EcommerceProductsApi.md#create_a_product_image_upload_urlv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images/upload-url | Create a product image upload URL
[**create_digital_product_v1**](EcommerceProductsApi.md#create_digital_product_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/digital | Create digital product
[**create_physical_product_v1**](EcommerceProductsApi.md#create_physical_product_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/physical | Create physical product
[**create_product_export_link_v1**](EcommerceProductsApi.md#create_product_export_link_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/export-url | Create product export link
[**delete_a_product_v1**](EcommerceProductsApi.md#delete_a_product_v1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Delete a product
[**list_products_v1**](EcommerceProductsApi.md#list_products_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/products | List products
[**preview_product_type_change_v1**](EcommerceProductsApi.md#preview_product_type_change_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type/preview | Preview product type change
[**sort_all_products_v1**](EcommerceProductsApi.md#sort_all_products_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/orders/batch | Sort all products
[**update_a_product_v1**](EcommerceProductsApi.md#update_a_product_v1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Update a product
[**upload_and_attach_a_product_image_v1**](EcommerceProductsApi.md#upload_and_attach_a_product_image_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images | Upload and attach a product image


# **change_product_type_v1**
> EcommerceV1ProductProductTypeChangeResource change_product_type_v1(store_id, ecommerce_v1_product_change_product_type_request)

Change product type

Change existing products between physical, service and digital, keeping their ID, name, description,
media, prices and links. Changes all listed products or none: if any is blocked (more than one
variant to digital, a free price to physical or service) nothing changes and 400
product_type_change_blocked is returned; preview the change first to see the reasons per product.
Products leave sales channels that do not sell the new type, and a product turning digital without a
file becomes Inactive. Booking, subscription, print on demand, gift card and donation products are
not supported. 402 product_type_not_allowed: the store's plan does not allow the type. 409
product_type_change_conflict: a product changed type at the same time; retry. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_change_product_type_request import EcommerceV1ProductChangeProductTypeRequest
from hostinger_api.models.ecommerce_v1_product_product_type_change_resource import EcommerceV1ProductProductTypeChangeResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_product_change_product_type_request = hostinger_api.EcommerceV1ProductChangeProductTypeRequest() # EcommerceV1ProductChangeProductTypeRequest | 

    try:
        # Change product type
        api_response = api_instance.change_product_type_v1(store_id, ecommerce_v1_product_change_product_type_request)
        print("The response of EcommerceProductsApi->change_product_type_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->change_product_type_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_product_change_product_type_request** | [**EcommerceV1ProductChangeProductTypeRequest**](EcommerceV1ProductChangeProductTypeRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductTypeChangeResource**](EcommerceV1ProductProductTypeChangeResource.md)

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
**402** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_product_image_upload_urlv1**
> EcommerceV1ProductProductImageUploadUrlResource create_a_product_image_upload_urlv1(store_id, product_id)

Create a product image upload URL

Returns a signed URL to upload a product image to (multipart/form-data POST). Then call the
attach-image endpoint with the returned object_name to scan and attach it to the product.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_product_image_upload_url_resource import EcommerceV1ProductProductImageUploadUrlResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store the product belongs to.
    product_id = 'prod_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the product the image will be attached to.

    try:
        # Create a product image upload URL
        api_response = api_instance.create_a_product_image_upload_urlv1(store_id, product_id)
        print("The response of EcommerceProductsApi->create_a_product_image_upload_urlv1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->create_a_product_image_upload_urlv1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store the product belongs to. | 
 **product_id** | **str**| The ID of the product the image will be attached to. | 

### Return type

[**EcommerceV1ProductProductImageUploadUrlResource**](EcommerceV1ProductProductImageUploadUrlResource.md)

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

# **create_digital_product_v1**
> EcommerceV1ProductProductCreationResource create_digital_product_v1(store_id, ecommerce_v1_product_create_digital_product_request)

Create digital product

Create a published digital product with a single variant and an optional external download link.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_create_digital_product_request import EcommerceV1ProductCreateDigitalProductRequest
from hostinger_api.models.ecommerce_v1_product_product_creation_resource import EcommerceV1ProductProductCreationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to create the product in.
    ecommerce_v1_product_create_digital_product_request = hostinger_api.EcommerceV1ProductCreateDigitalProductRequest() # EcommerceV1ProductCreateDigitalProductRequest | 

    try:
        # Create digital product
        api_response = api_instance.create_digital_product_v1(store_id, ecommerce_v1_product_create_digital_product_request)
        print("The response of EcommerceProductsApi->create_digital_product_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->create_digital_product_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to create the product in. | 
 **ecommerce_v1_product_create_digital_product_request** | [**EcommerceV1ProductCreateDigitalProductRequest**](EcommerceV1ProductCreateDigitalProductRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductCreationResource**](EcommerceV1ProductProductCreationResource.md)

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

# **create_physical_product_v1**
> EcommerceV1ProductProductCreationResource create_physical_product_v1(store_id, ecommerce_v1_product_create_physical_product_request)

Create physical product

Create a published physical product with a single variant priced in the store currency.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_create_physical_product_request import EcommerceV1ProductCreatePhysicalProductRequest
from hostinger_api.models.ecommerce_v1_product_product_creation_resource import EcommerceV1ProductProductCreationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to create the product in.
    ecommerce_v1_product_create_physical_product_request = hostinger_api.EcommerceV1ProductCreatePhysicalProductRequest() # EcommerceV1ProductCreatePhysicalProductRequest | 

    try:
        # Create physical product
        api_response = api_instance.create_physical_product_v1(store_id, ecommerce_v1_product_create_physical_product_request)
        print("The response of EcommerceProductsApi->create_physical_product_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->create_physical_product_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to create the product in. | 
 **ecommerce_v1_product_create_physical_product_request** | [**EcommerceV1ProductCreatePhysicalProductRequest**](EcommerceV1ProductCreatePhysicalProductRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductCreationResource**](EcommerceV1ProductProductCreationResource.md)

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

# **create_product_export_link_v1**
> EcommerceV1ProductProductExportUrlResource create_product_export_link_v1(store_id)

Create product export link

Create a download link for a CSV of every product in the store, in any status or type, with one row
per variant, for a backup, a spreadsheet copy or moving the catalogue elsewhere. The export always
covers the whole store and cannot be filtered; editing the file changes nothing in the store. The
link works for 15 minutes and at most 3 downloads. 429 product_export_cooldown: an export link was
created moments ago or an export is downloading; try again later instead of retrying in a loop.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_product_export_url_resource import EcommerceV1ProductProductExportUrlResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.

    try:
        # Create product export link
        api_response = api_instance.create_product_export_link_v1(store_id)
        print("The response of EcommerceProductsApi->create_product_export_link_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->create_product_export_link_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 

### Return type

[**EcommerceV1ProductProductExportUrlResource**](EcommerceV1ProductProductExportUrlResource.md)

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
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_a_product_v1**
> EcommerceV1ProductProductDeletedResource delete_a_product_v1(store_id, product_id)

Delete a product

Delete a product and its variants from the store. A subscription product with active
subscribers is archived instead of deleted so its data stays available.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_product_deleted_resource import EcommerceV1ProductProductDeletedResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store that owns the product.
    product_id = 'prod_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the product to delete.

    try:
        # Delete a product
        api_response = api_instance.delete_a_product_v1(store_id, product_id)
        print("The response of EcommerceProductsApi->delete_a_product_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->delete_a_product_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store that owns the product. | 
 **product_id** | **str**| The ID of the product to delete. | 

### Return type

[**EcommerceV1ProductProductDeletedResource**](EcommerceV1ProductProductDeletedResource.md)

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

# **list_products_v1**
> EcommerceListProductsV1200Response list_products_v1(store_id, product_ids=product_ids, status=status, q=q, include=include, page=page)

List products

List a store's products newest first as lean summaries (name, status, thumbnail, variant
count and price range). Prices are integers in the smallest currency unit and live on
variants. Filter by status, free text or a set of product ids. Use include=variants to
embed each product's variants with prices and inventory, and include=media to embed its media.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_list_products_v1200_response import EcommerceListProductsV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to list products for.
    product_ids = ['product_ids_example'] # List[str] | Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids. (optional)
    status = ['status_example'] # List[str] | Product statuses to include. (optional)
    q = 'blue shirt' # str | Free-text search over product title and SKU. (optional)
    include = ['include_example'] # List[str] | Opt-in heavy data: \"variants\" embeds each product's variants; \"media\" embeds its media. (optional)
    page = 1 # int | Page number (optional)

    try:
        # List products
        api_response = api_instance.list_products_v1(store_id, product_ids=product_ids, status=status, q=q, include=include, page=page)
        print("The response of EcommerceProductsApi->list_products_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->list_products_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to list products for. | 
 **product_ids** | [**List[str]**](str.md)| Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids. | [optional] 
 **status** | [**List[str]**](str.md)| Product statuses to include. | [optional] 
 **q** | **str**| Free-text search over product title and SKU. | [optional] 
 **include** | [**List[str]**](str.md)| Opt-in heavy data: \&quot;variants\&quot; embeds each product&#39;s variants; \&quot;media\&quot; embeds its media. | [optional] 
 **page** | **int**| Page number | [optional] 

### Return type

[**EcommerceListProductsV1200Response**](EcommerceListProductsV1200Response.md)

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

# **preview_product_type_change_v1**
> EcommerceV1ProductProductTypeChangePreviewResource preview_product_type_change_v1(store_id, ecommerce_v1_product_change_product_type_request)

Preview product type change

Show, without changing anything, what changing products between physical, service and digital would
do: which are blocked and why, which become Inactive, which sales channels they leave and which data
stays stored but unused. Call it before changing the type. Booking, subscription, print on demand,
gift card and donation products are not supported. 402 product_type_not_allowed: the store's plan
does not allow the type. Errors return the upstream code in `message`, as `[Ecommerce:<code>]
<reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_change_product_type_request import EcommerceV1ProductChangeProductTypeRequest
from hostinger_api.models.ecommerce_v1_product_product_type_change_preview_resource import EcommerceV1ProductProductTypeChangePreviewResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_product_change_product_type_request = hostinger_api.EcommerceV1ProductChangeProductTypeRequest() # EcommerceV1ProductChangeProductTypeRequest | 

    try:
        # Preview product type change
        api_response = api_instance.preview_product_type_change_v1(store_id, ecommerce_v1_product_change_product_type_request)
        print("The response of EcommerceProductsApi->preview_product_type_change_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->preview_product_type_change_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_product_change_product_type_request** | [**EcommerceV1ProductChangeProductTypeRequest**](EcommerceV1ProductChangeProductTypeRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductTypeChangePreviewResource**](EcommerceV1ProductProductTypeChangePreviewResource.md)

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
**402** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sort_all_products_v1**
> EcommerceV1ProductProductsSortResource sort_all_products_v1(store_id, ecommerce_v1_product_sort_products_request)

Sort all products

Set how the store's All products list (the whole catalogue, not one category) is ordered: `sort`
picks a sort (title, price, inventory, date added or bestsellers) or `custom` for the hand-arranged
order, and `moves` place products right after another one. Choosing a sort keeps the hand-arranged
order, so `custom` brings it back. `moves` act on the order currently shown (the sent `sort`, else
the store's sort, else the hand-arranged order), save the result as the new hand-arranged order and
switch the list to `custom`. Returns the sort now in effect.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_products_sort_resource import EcommerceV1ProductProductsSortResource
from hostinger_api.models.ecommerce_v1_product_sort_products_request import EcommerceV1ProductSortProductsRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_product_sort_products_request = hostinger_api.EcommerceV1ProductSortProductsRequest() # EcommerceV1ProductSortProductsRequest | 

    try:
        # Sort all products
        api_response = api_instance.sort_all_products_v1(store_id, ecommerce_v1_product_sort_products_request)
        print("The response of EcommerceProductsApi->sort_all_products_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->sort_all_products_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_product_sort_products_request** | [**EcommerceV1ProductSortProductsRequest**](EcommerceV1ProductSortProductsRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductsSortResource**](EcommerceV1ProductProductsSortResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_product_v1**
> EcommerceV1ProductProductResponseResource update_a_product_v1(store_id, product_id, ecommerce_v1_product_update_request)

Update a product

Update a product's name, description, status, SEO settings or collections. Set status to
published to make it buyable, draft to hide it, or archived to retire it. SEO settings (title,
description, slug) left out keep their values. collection_changes adds or removes collections
without touching the others. Variants, prices and inventory are managed through the variant
endpoints, not here. Returns the updated product summary.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_product_response_resource import EcommerceV1ProductProductResponseResource
from hostinger_api.models.ecommerce_v1_product_update_request import EcommerceV1ProductUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store that owns the product.
    product_id = 'prod_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the product to update.
    ecommerce_v1_product_update_request = hostinger_api.EcommerceV1ProductUpdateRequest() # EcommerceV1ProductUpdateRequest | 

    try:
        # Update a product
        api_response = api_instance.update_a_product_v1(store_id, product_id, ecommerce_v1_product_update_request)
        print("The response of EcommerceProductsApi->update_a_product_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->update_a_product_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store that owns the product. | 
 **product_id** | **str**| The ID of the product to update. | 
 **ecommerce_v1_product_update_request** | [**EcommerceV1ProductUpdateRequest**](EcommerceV1ProductUpdateRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductResponseResource**](EcommerceV1ProductProductResponseResource.md)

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

# **upload_and_attach_a_product_image_v1**
> EcommerceV1ProductProductImageUploadResource upload_and_attach_a_product_image_v1(store_id, product_id, ecommerce_v1_product_upload_product_image_request)

Upload and attach a product image

Fetch a raster image (JPEG, PNG, GIF or WebP, max 15MB) from a URL and attach it to a product in a
single call. Image downloads require HTTPS on port 443 without embedded credentials. At most one redirect
is allowed, and its destination must meet the same requirements. Private or reserved network
destinations, unsupported URLs and longer redirect chains are rejected. The image is virus-scanned
and validated by content, then stored on the CDN. Set is_thumbnail to make it the product's primary image.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_product_product_image_upload_resource import EcommerceV1ProductProductImageUploadResource
from hostinger_api.models.ecommerce_v1_product_upload_product_image_request import EcommerceV1ProductUploadProductImageRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceProductsApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store the product belongs to.
    product_id = 'prod_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the product to attach the image to.
    ecommerce_v1_product_upload_product_image_request = hostinger_api.EcommerceV1ProductUploadProductImageRequest() # EcommerceV1ProductUploadProductImageRequest | 

    try:
        # Upload and attach a product image
        api_response = api_instance.upload_and_attach_a_product_image_v1(store_id, product_id, ecommerce_v1_product_upload_product_image_request)
        print("The response of EcommerceProductsApi->upload_and_attach_a_product_image_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceProductsApi->upload_and_attach_a_product_image_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store the product belongs to. | 
 **product_id** | **str**| The ID of the product to attach the image to. | 
 **ecommerce_v1_product_upload_product_image_request** | [**EcommerceV1ProductUploadProductImageRequest**](EcommerceV1ProductUploadProductImageRequest.md)|  | 

### Return type

[**EcommerceV1ProductProductImageUploadResource**](EcommerceV1ProductProductImageUploadResource.md)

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
**502** | Error response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

