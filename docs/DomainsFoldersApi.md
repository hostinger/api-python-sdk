# hostinger_api.DomainsFoldersApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_domains_to_folder_v1**](DomainsFoldersApi.md#add_domains_to_folder_v1) | **POST** /api/domains/v1/folders/{folderId}/domains | Add domains to folder
[**create_domain_folder_v1**](DomainsFoldersApi.md#create_domain_folder_v1) | **POST** /api/domains/v1/folders | Create domain folder
[**delete_domain_folder_v1**](DomainsFoldersApi.md#delete_domain_folder_v1) | **DELETE** /api/domains/v1/folders/{folderId} | Delete domain folder
[**get_domain_folder_list_v1**](DomainsFoldersApi.md#get_domain_folder_list_v1) | **GET** /api/domains/v1/folders | Get domain folder list
[**remove_domains_from_folder_v1**](DomainsFoldersApi.md#remove_domains_from_folder_v1) | **DELETE** /api/domains/v1/folders/{folderId}/domains | Remove domains from folder
[**update_domain_folder_v1**](DomainsFoldersApi.md#update_domain_folder_v1) | **PATCH** /api/domains/v1/folders/{folderId} | Update domain folder


# **add_domains_to_folder_v1**
> DomainsV1FolderFolderResource add_domains_to_folder_v1(folder_id, domains_v1_folder_manage_domains_request)

Add domains to folder

Add domains to a domain folder.

A domain is in one of your folders at a time: adding it to this folder removes it from your other folders.
Domains that are not in your portfolio are skipped.

Use this endpoint to group domains of the portfolio in a folder.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource
from hostinger_api.models.domains_v1_folder_manage_domains_request import DomainsV1FolderManageDomainsRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DomainsFoldersApi(api_client)
    folder_id = 1234 # int | Folder ID
    domains_v1_folder_manage_domains_request = hostinger_api.DomainsV1FolderManageDomainsRequest() # DomainsV1FolderManageDomainsRequest | 

    try:
        # Add domains to folder
        api_response = api_instance.add_domains_to_folder_v1(folder_id, domains_v1_folder_manage_domains_request)
        print("The response of DomainsFoldersApi->add_domains_to_folder_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->add_domains_to_folder_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **int**| Folder ID | 
 **domains_v1_folder_manage_domains_request** | [**DomainsV1FolderManageDomainsRequest**](DomainsV1FolderManageDomainsRequest.md)|  | 

### Return type

[**DomainsV1FolderFolderResource**](DomainsV1FolderFolderResource.md)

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

# **create_domain_folder_v1**
> DomainsV1FolderFolderResource create_domain_folder_v1(domains_v1_folder_store_request)

Create domain folder

Create a domain folder.

Folder names are unique within an account, and an account can have up to 50 folders.

Use this endpoint to group domains in the portfolio.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource
from hostinger_api.models.domains_v1_folder_store_request import DomainsV1FolderStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DomainsFoldersApi(api_client)
    domains_v1_folder_store_request = hostinger_api.DomainsV1FolderStoreRequest() # DomainsV1FolderStoreRequest | 

    try:
        # Create domain folder
        api_response = api_instance.create_domain_folder_v1(domains_v1_folder_store_request)
        print("The response of DomainsFoldersApi->create_domain_folder_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->create_domain_folder_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domains_v1_folder_store_request** | [**DomainsV1FolderStoreRequest**](DomainsV1FolderStoreRequest.md)|  | 

### Return type

[**DomainsV1FolderFolderResource**](DomainsV1FolderFolderResource.md)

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

# **delete_domain_folder_v1**
> CommonSuccessEmptyResource delete_domain_folder_v1(folder_id)

Delete domain folder

Delete a domain folder.

The domains in the folder are not deleted; they are only removed from the folder.

Use this endpoint to remove folders that are no longer needed.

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
    api_instance = hostinger_api.DomainsFoldersApi(api_client)
    folder_id = 1234 # int | Folder ID

    try:
        # Delete domain folder
        api_response = api_instance.delete_domain_folder_v1(folder_id)
        print("The response of DomainsFoldersApi->delete_domain_folder_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->delete_domain_folder_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **int**| Folder ID | 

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
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_domain_folder_list_v1**
> List[DomainsV1FolderFolderResource] get_domain_folder_list_v1()

Get domain folder list

Retrieve the domain folders of your account.

Use this endpoint to view how domains in the portfolio are organized.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DomainsFoldersApi(api_client)

    try:
        # Get domain folder list
        api_response = api_instance.get_domain_folder_list_v1()
        print("The response of DomainsFoldersApi->get_domain_folder_list_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->get_domain_folder_list_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[DomainsV1FolderFolderResource]**](DomainsV1FolderFolderResource.md)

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

# **remove_domains_from_folder_v1**
> DomainsV1FolderFolderResource remove_domains_from_folder_v1(folder_id, domains_v1_folder_manage_domains_request)

Remove domains from folder

Remove domains from a domain folder.

The domains stay in your portfolio. Domains that are not in the folder are skipped.

Use this endpoint to take domains out of a folder.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource
from hostinger_api.models.domains_v1_folder_manage_domains_request import DomainsV1FolderManageDomainsRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DomainsFoldersApi(api_client)
    folder_id = 1234 # int | Folder ID
    domains_v1_folder_manage_domains_request = hostinger_api.DomainsV1FolderManageDomainsRequest() # DomainsV1FolderManageDomainsRequest | 

    try:
        # Remove domains from folder
        api_response = api_instance.remove_domains_from_folder_v1(folder_id, domains_v1_folder_manage_domains_request)
        print("The response of DomainsFoldersApi->remove_domains_from_folder_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->remove_domains_from_folder_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **int**| Folder ID | 
 **domains_v1_folder_manage_domains_request** | [**DomainsV1FolderManageDomainsRequest**](DomainsV1FolderManageDomainsRequest.md)|  | 

### Return type

[**DomainsV1FolderFolderResource**](DomainsV1FolderFolderResource.md)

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

# **update_domain_folder_v1**
> DomainsV1FolderFolderResource update_domain_folder_v1(folder_id, domains_v1_folder_update_request)

Update domain folder

Rename a domain folder or change its position in the folder list.

Only the fields sent are changed.

Use this endpoint to rename or reorder folders.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.domains_v1_folder_folder_resource import DomainsV1FolderFolderResource
from hostinger_api.models.domains_v1_folder_update_request import DomainsV1FolderUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DomainsFoldersApi(api_client)
    folder_id = 1234 # int | Folder ID
    domains_v1_folder_update_request = hostinger_api.DomainsV1FolderUpdateRequest() # DomainsV1FolderUpdateRequest | 

    try:
        # Update domain folder
        api_response = api_instance.update_domain_folder_v1(folder_id, domains_v1_folder_update_request)
        print("The response of DomainsFoldersApi->update_domain_folder_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DomainsFoldersApi->update_domain_folder_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **int**| Folder ID | 
 **domains_v1_folder_update_request** | [**DomainsV1FolderUpdateRequest**](DomainsV1FolderUpdateRequest.md)|  | 

### Return type

[**DomainsV1FolderFolderResource**](DomainsV1FolderFolderResource.md)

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

