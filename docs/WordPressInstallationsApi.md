# hostinger_api.WordPressInstallationsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_if_word_press_installations_are_valid_v1**](WordPressInstallationsApi.md#check_if_word_press_installations_are_valid_v1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/check-is-valid | Check if WordPress installations are valid
[**delete_word_press_installation_v1**](WordPressInstallationsApi.md#delete_word_press_installation_v1) | **DELETE** /api/hosting/v1/accounts/{username}/wordpress/{software} | Delete WordPress installation
[**delete_word_press_installation_v2**](WordPressInstallationsApi.md#delete_word_press_installation_v2) | **DELETE** /api/hosting/v2/accounts/{username}/wordpress/{software} | Delete WordPress installation
[**detect_word_press_installations_v1**](WordPressInstallationsApi.md#detect_word_press_installations_v1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/detect | Detect WordPress installations
[**get_installation_jwt_token_v1**](WordPressInstallationsApi.md#get_installation_jwt_token_v1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/jwt-token | Get installation JWT token
[**import_word_press_website_v1**](WordPressInstallationsApi.md#import_word_press_website_v1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/wordpress/import | Import WordPress website
[**install_word_press_v1**](WordPressInstallationsApi.md#install_word_press_v1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations | Install WordPress
[**list_available_word_press_core_updates_v1**](WordPressInstallationsApi.md#list_available_word_press_core_updates_v1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/updates | List available WordPress core updates
[**list_word_press_installations_v1**](WordPressInstallationsApi.md#list_word_press_installations_v1) | **GET** /api/hosting/v1/wordpress/installations | List WordPress installations
[**reset_word_press_site_urlv1**](WordPressInstallationsApi.md#reset_word_press_site_urlv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset | Reset WordPress site URL
[**show_word_press_core_version_v1**](WordPressInstallationsApi.md#show_word_press_core_version_v1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/version | Show WordPress core version
[**show_word_press_site_urlv1**](WordPressInstallationsApi.md#show_word_press_site_urlv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url | Show WordPress site URL
[**update_word_press_core_v1**](WordPressInstallationsApi.md#update_word_press_core_v1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/update | Update WordPress core


# **check_if_word_press_installations_are_valid_v1**
> List[WordPressV1InstallationsCheckIsValidResultResource] check_if_word_press_installations_are_valid_v1(username, word_press_v1_installations_check_is_valid_request)

Check if WordPress installations are valid

Check whether one or more WordPress installations are valid. An installation
is valid when WordPress core is intact: its files are present and WordPress
loads with plugins and themes skipped.

An error in a plugin or theme does not make an installation invalid, so a
website that answers with an error can still be valid. To look for such an
error, read the website's error log with
GET /api/hosting/v1/accounts/{username}/websites/{domain}/error-logs.

Provide the WordPress installation (software) identifiers in the body. They
can be obtained from GET /api/hosting/v1/wordpress/installations (the `id`
field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_check_is_valid_request import WordPressV1InstallationsCheckIsValidRequest
from hostinger_api.models.word_press_v1_installations_check_is_valid_result_resource import WordPressV1InstallationsCheckIsValidResultResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    word_press_v1_installations_check_is_valid_request = hostinger_api.WordPressV1InstallationsCheckIsValidRequest() # WordPressV1InstallationsCheckIsValidRequest | 

    try:
        # Check if WordPress installations are valid
        api_response = api_instance.check_if_word_press_installations_are_valid_v1(username, word_press_v1_installations_check_is_valid_request)
        print("The response of WordPressInstallationsApi->check_if_word_press_installations_are_valid_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->check_if_word_press_installations_are_valid_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **word_press_v1_installations_check_is_valid_request** | [**WordPressV1InstallationsCheckIsValidRequest**](WordPressV1InstallationsCheckIsValidRequest.md)|  | 

### Return type

[**List[WordPressV1InstallationsCheckIsValidResultResource]**](WordPressV1InstallationsCheckIsValidResultResource.md)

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

# **delete_word_press_installation_v1**
> CommonSuccessEmptyResource delete_word_press_installation_v1(username, software, word_press_v1_installations_delete_installation_request)

Delete WordPress installation

Deprecated: use `DELETE /api/hosting/v2/accounts/{username}/wordpress/{software}` instead.

Delete the specified WordPress installation, with optional file and database
removal. This removes all associated components including plugins, themes,
staging websites and any other related data.

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.word_press_v1_installations_delete_installation_request import WordPressV1InstallationsDeleteInstallationRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier
    word_press_v1_installations_delete_installation_request = hostinger_api.WordPressV1InstallationsDeleteInstallationRequest() # WordPressV1InstallationsDeleteInstallationRequest | 

    try:
        # Delete WordPress installation
        api_response = api_instance.delete_word_press_installation_v1(username, software, word_press_v1_installations_delete_installation_request)
        print("The response of WordPressInstallationsApi->delete_word_press_installation_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->delete_word_press_installation_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 
 **word_press_v1_installations_delete_installation_request** | [**WordPressV1InstallationsDeleteInstallationRequest**](WordPressV1InstallationsDeleteInstallationRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success empty response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_word_press_installation_v2**
> HostingV1JobsAcceptedJobResource delete_word_press_installation_v2(username, software, word_press_v1_installations_delete_installation_request)

Delete WordPress installation

Delete the specified WordPress installation, with optional file and database
removal. This removes all associated components including plugins, themes,
staging websites and any other related data.

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

This operation is asynchronous: the 202 response means the deletion is queued, not
finished, and returns a `job_id`. Poll `Get job status` with it every few seconds
until `status` is `succeeded`, or `failed` with the reason in `error.message`.

Returns 409 with a `job_id` while a deletion of the same installation is already
queued or running. Poll that job until it finishes, then retry the request.

The deletion job fails if another change to the installation, such as a core
update, is still running. Wait for that job to finish, then retry the deletion.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_jobs_accepted_job_resource import HostingV1JobsAcceptedJobResource
from hostinger_api.models.word_press_v1_installations_delete_installation_request import WordPressV1InstallationsDeleteInstallationRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier
    word_press_v1_installations_delete_installation_request = hostinger_api.WordPressV1InstallationsDeleteInstallationRequest() # WordPressV1InstallationsDeleteInstallationRequest | 

    try:
        # Delete WordPress installation
        api_response = api_instance.delete_word_press_installation_v2(username, software, word_press_v1_installations_delete_installation_request)
        print("The response of WordPressInstallationsApi->delete_word_press_installation_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->delete_word_press_installation_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 
 **word_press_v1_installations_delete_installation_request** | [**WordPressV1InstallationsDeleteInstallationRequest**](WordPressV1InstallationsDeleteInstallationRequest.md)|  | 

### Return type

[**HostingV1JobsAcceptedJobResource**](HostingV1JobsAcceptedJobResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**409** | Conflict response: the same operation is already queued or running. Poll &#x60;Get job status&#x60; with the returned &#x60;job_id&#x60; until it is &#x60;succeeded&#x60; or &#x60;failed&#x60;, then retry the request. When &#x60;job_id&#x60; is null, wait and retry the request. |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **detect_word_press_installations_v1**
> CommonSuccessEmptyResource detect_word_press_installations_v1(username)

Detect WordPress installations

Trigger a background scan to detect WordPress installations for the account.

This operation is asynchronous: a successful response only means the scan has
been queued. Poll GET /api/hosting/v1/wordpress/installations to fetch the
detected installations once the scan completes.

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
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # Detect WordPress installations
        api_response = api_instance.detect_word_press_installations_v1(username)
        print("The response of WordPressInstallationsApi->detect_word_press_installations_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->detect_word_press_installations_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 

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
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_installation_jwt_token_v1**
> WordPressV1InstallationsJwtTokenResource get_installation_jwt_token_v1(username, software)

Get installation JWT token

Return a JWT token used to authenticate requests against the specified
WordPress installation, including its MCP (Model Context Protocol) endpoint.

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_jwt_token_resource import WordPressV1InstallationsJwtTokenResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier

    try:
        # Get installation JWT token
        api_response = api_instance.get_installation_jwt_token_v1(username, software)
        print("The response of WordPressInstallationsApi->get_installation_jwt_token_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->get_installation_jwt_token_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 

### Return type

[**WordPressV1InstallationsJwtTokenResource**](WordPressV1InstallationsJwtTokenResource.md)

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

# **import_word_press_website_v1**
> CommonSuccessEmptyResource import_word_press_website_v1(username, domain, word_press_v1_installations_import_word_press_request)

Import WordPress website

Import WordPress website to the specified domain.

WARNING: this overwrites the website's existing contents and cannot be undone —
verify this is intended before calling this endpoint.

This endpoint allows you to import a WordPress website from archive and
database files that have been uploaded to the website's directory.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.word_press_v1_installations_import_word_press_request import WordPressV1InstallationsImportWordPressRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    domain = 'mydomain.tld' # str | Domain name
    word_press_v1_installations_import_word_press_request = hostinger_api.WordPressV1InstallationsImportWordPressRequest() # WordPressV1InstallationsImportWordPressRequest | 

    try:
        # Import WordPress website
        api_response = api_instance.import_word_press_website_v1(username, domain, word_press_v1_installations_import_word_press_request)
        print("The response of WordPressInstallationsApi->import_word_press_website_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->import_word_press_website_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **domain** | **str**| Domain name | 
 **word_press_v1_installations_import_word_press_request** | [**WordPressV1InstallationsImportWordPressRequest**](WordPressV1InstallationsImportWordPressRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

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

# **install_word_press_v1**
> CommonSuccessEmptyResource install_word_press_v1(username, word_press_v1_installations_install_word_press_request)

Install WordPress

Install WordPress on an existing website.

The website must already exist before calling this endpoint. To create a new
website first, use POST /api/hosting/v1/orders/{order_id}/onboardings
(`hosting_websites_create`) and poll GET /api/hosting/v1/onboardings
(`hosting_websites_list-setups`) with the `domain` filter until its `status` is
`completed`.

Send `type: headless` to turn a headless website (for example one created by
`hosting_websites_create` with `type: headless_empty`) into a headless WordPress
website: WordPress is installed into the `cms` directory with the Hostinger headless
MU plugin and the website is marked as a headless WordPress website. `directory` is
not allowed with it. The target website must be an empty headless website
(`headless_empty`): the headless install rewrites the root `.htaccess`, so any other
website, including a headless website that already has WordPress or a PocketBase
backend, is rejected with 422. To replace a PocketBase backend with WordPress, delete
it first with `Delete PocketBase backend`.

When `overwrite` is false (the default), the target directory (the document root,
`directory` inside it, or `cms` for `type: headless`) must be empty: a directory
holding any file other than Hostinger's placeholder `default.php` is rejected with
422, with the error under `errors.directory`. A directory that does not exist yet
counts as empty and is created by the install.

WARNING: `overwrite: true` replaces the directory's existing files, including an
existing WordPress site, and cannot be undone. Before sending it, check
GET /api/hosting/v1/wordpress/installations (`wordpress_installations_list`)
filtered by username and domain to make sure nothing there needs to be kept.

This operation is asynchronous: a successful response only means the install
job has been queued, not that WordPress is ready. Installation typically
takes 1-2 minutes. Poll GET /api/hosting/v1/wordpress/installations
(`wordpress_installations_list`) filtered by username and domain to track
progress. When the installation appears in that list, WordPress is ready.

Returns 422 when the account already uses all the databases its plan allows,
unless `database.name` is an existing database on the account.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.word_press_v1_installations_install_word_press_request import WordPressV1InstallationsInstallWordPressRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    word_press_v1_installations_install_word_press_request = hostinger_api.WordPressV1InstallationsInstallWordPressRequest() # WordPressV1InstallationsInstallWordPressRequest | 

    try:
        # Install WordPress
        api_response = api_instance.install_word_press_v1(username, word_press_v1_installations_install_word_press_request)
        print("The response of WordPressInstallationsApi->install_word_press_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->install_word_press_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **word_press_v1_installations_install_word_press_request** | [**WordPressV1InstallationsInstallWordPressRequest**](WordPressV1InstallationsInstallWordPressRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success empty response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_available_word_press_core_updates_v1**
> List[WordPressV1InstallationsUpdateResource] list_available_word_press_core_updates_v1(username, software)

List available WordPress core updates

List available WordPress core updates for the specified installation.

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_update_resource import WordPressV1InstallationsUpdateResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier

    try:
        # List available WordPress core updates
        api_response = api_instance.list_available_word_press_core_updates_v1(username, software)
        print("The response of WordPressInstallationsApi->list_available_word_press_core_updates_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->list_available_word_press_core_updates_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 

### Return type

[**List[WordPressV1InstallationsUpdateResource]**](WordPressV1InstallationsUpdateResource.md)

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

# **list_word_press_installations_v1**
> List[WordPressV1InstallationsWordPressInstallationResource] list_word_press_installations_v1(username=username, domain=domain, ownership=ownership)

List WordPress installations

List WordPress installations on shared and cloud web hosting accounts (the
`/api/hosting/v1` family, identified by `username`) accessible to the
authenticated client.

Agency Plan websites are not included. To work with WordPress on an Agency Plan
website, list them with GET /api/agency-hosting/v1/websites?website_types=wordpress
and read their details with
GET /api/agency-hosting/v1/websites/{website_uid}/wordpress/settings. An account
that only has Agency Plan websites receives an empty list from this endpoint.

Use this endpoint to discover existing WordPress installations and to poll
for installation status after calling the install endpoint. When a newly
requested installation appears in this list, WordPress is ready. Filter by
username and domain to narrow results to a specific website.

Each installation includes a `valid` flag and, when invalid, a
`validationError` describing why.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_word_press_installation_resource import WordPressV1InstallationsWordPressInstallationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Filter by hosting account username (optional)
    domain = 'example.com' # str | Filter by domain name (case-insensitive substring match) (optional)
    ownership = 'owned' # str | Filter by ownership type. Defaults to \"owned\". Use \"all\" to include both owned and managed installations. (optional)

    try:
        # List WordPress installations
        api_response = api_instance.list_word_press_installations_v1(username=username, domain=domain, ownership=ownership)
        print("The response of WordPressInstallationsApi->list_word_press_installations_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->list_word_press_installations_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Filter by hosting account username | [optional] 
 **domain** | **str**| Filter by domain name (case-insensitive substring match) | [optional] 
 **ownership** | **str**| Filter by ownership type. Defaults to \&quot;owned\&quot;. Use \&quot;all\&quot; to include both owned and managed installations. | [optional] 

### Return type

[**List[WordPressV1InstallationsWordPressInstallationResource]**](WordPressV1InstallationsWordPressInstallationResource.md)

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

# **reset_word_press_site_urlv1**
> CommonSuccessEmptyResource reset_word_press_site_urlv1(username, software)

Reset WordPress site URL

Resets the site URL of the WordPress installation: `site_url` and `home` are set to the
domain and directory the installation is registered on. Use it when the site still links to
another domain, for example after a domain change or a migration. It cannot be undone, so do
not reset a site that is deliberately served from another domain. A disabled (suspended)
account is refused.

When the old address is on another domain, it is also replaced across the database of the
site. When the old address is on the domain of the installation and only its directory
differs, the database content is left as it is. Nothing changes when neither of the two
values is a valid URL.

The request is accepted and the reset runs afterwards; no result is returned. Confirm it
after a minute or two with GET /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url:
`site_url` and `home` then hold the domain and directory of the installation. If they have
not changed after a few minutes, the reset did not apply and can be run again. That
operation confirms the two values only: the database content is replaced after them and the
outcome of that replacement is not reported.

Provide the WordPress installation (software) identifier in the path. It can be obtained
from GET /api/hosting/v1/wordpress/installations (the `id` field).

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
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier

    try:
        # Reset WordPress site URL
        api_response = api_instance.reset_word_press_site_urlv1(username, software)
        print("The response of WordPressInstallationsApi->reset_word_press_site_urlv1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->reset_word_press_site_urlv1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 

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
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **show_word_press_core_version_v1**
> WordPressV1InstallationsVersionResource show_word_press_core_version_v1(username, software)

Show WordPress core version

Show the WordPress core version for the specified installation, along with
known vulnerabilities affecting it.

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_version_resource import WordPressV1InstallationsVersionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier

    try:
        # Show WordPress core version
        api_response = api_instance.show_word_press_core_version_v1(username, software)
        print("The response of WordPressInstallationsApi->show_word_press_core_version_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->show_word_press_core_version_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 

### Return type

[**WordPressV1InstallationsVersionResource**](WordPressV1InstallationsVersionResource.md)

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

# **show_word_press_site_urlv1**
> WordPressV1InstallationsSiteUrlResource show_word_press_site_urlv1(username, software)

Show WordPress site URL

Returns the addresses the WordPress installation is set to use: `site_url` and `home`.
Compare both with the domain of the installation to find one that still points to another
domain, for example after a domain change or a migration. Such an installation can be reset
with POST /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset.

Provide the WordPress installation (software) identifier in the path. It can be obtained
from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.word_press_v1_installations_site_url_resource import WordPressV1InstallationsSiteUrlResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier

    try:
        # Show WordPress site URL
        api_response = api_instance.show_word_press_site_urlv1(username, software)
        print("The response of WordPressInstallationsApi->show_word_press_site_urlv1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->show_word_press_site_urlv1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 

### Return type

[**WordPressV1InstallationsSiteUrlResource**](WordPressV1InstallationsSiteUrlResource.md)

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

# **update_word_press_core_v1**
> HostingV1JobsAcceptedJobResource update_word_press_core_v1(username, software, word_press_v1_installations_update_installation_request)

Update WordPress core

Update the WordPress core for the specified installation (minor update or a
specific version).

Provide the WordPress installation (software) identifier in the path. It can
be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

This operation is asynchronous: the 202 response means the update is queued, not
finished, and returns a `job_id`. Poll `Get job status` with it every few seconds
until `status` is `succeeded`, or `failed` with the reason in `error.message`.

Returns 409 with a `job_id` while a core update of the same installation is already
queued or running. Poll that job until it finishes, then retry the request.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_jobs_accepted_job_resource import HostingV1JobsAcceptedJobResource
from hostinger_api.models.word_press_v1_installations_update_installation_request import WordPressV1InstallationsUpdateInstallationRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.WordPressInstallationsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    software = '1232456789' # str | WordPress installation (software) identifier
    word_press_v1_installations_update_installation_request = hostinger_api.WordPressV1InstallationsUpdateInstallationRequest() # WordPressV1InstallationsUpdateInstallationRequest | 

    try:
        # Update WordPress core
        api_response = api_instance.update_word_press_core_v1(username, software, word_press_v1_installations_update_installation_request)
        print("The response of WordPressInstallationsApi->update_word_press_core_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WordPressInstallationsApi->update_word_press_core_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **software** | **str**| WordPress installation (software) identifier | 
 **word_press_v1_installations_update_installation_request** | [**WordPressV1InstallationsUpdateInstallationRequest**](WordPressV1InstallationsUpdateInstallationRequest.md)|  | 

### Return type

[**HostingV1JobsAcceptedJobResource**](HostingV1JobsAcceptedJobResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**409** | Conflict response: the same operation is already queued or running. Poll &#x60;Get job status&#x60; with the returned &#x60;job_id&#x60; until it is &#x60;succeeded&#x60; or &#x60;failed&#x60;, then retry the request. When &#x60;job_id&#x60; is null, wait and retry the request. |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

