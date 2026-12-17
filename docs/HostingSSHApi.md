# hostinger_api.HostingSSHApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_ssh_key_v1**](HostingSSHApi.md#add_ssh_key_v1) | **POST** /api/hosting/v1/accounts/{username}/ssh/keys | Add SSH key
[**delete_ssh_key_v1**](HostingSSHApi.md#delete_ssh_key_v1) | **DELETE** /api/hosting/v1/accounts/{username}/ssh/keys | Delete SSH key
[**disable_ssh_access_v1**](HostingSSHApi.md#disable_ssh_access_v1) | **POST** /api/hosting/v1/accounts/{username}/ssh/disable | Disable SSH access
[**enable_ssh_access_v1**](HostingSSHApi.md#enable_ssh_access_v1) | **POST** /api/hosting/v1/accounts/{username}/ssh/enable | Enable SSH access
[**get_ssh_access_status_v1**](HostingSSHApi.md#get_ssh_access_status_v1) | **GET** /api/hosting/v1/accounts/{username}/ssh/status | Get SSH access status
[**list_ssh_keys_v1**](HostingSSHApi.md#list_ssh_keys_v1) | **GET** /api/hosting/v1/accounts/{username}/ssh/keys | List SSH keys


# **add_ssh_key_v1**
> HostingV1SshSshKeyResource add_ssh_key_v1(username, hosting_v1_ssh_add_ssh_key_request)

Add SSH key

Authorizes an SSH public key to log in to the hosting account over SSH and SFTP without a
password, and returns the stored key. Confirm with the user before calling it, because
whoever holds the matching private key gets shell access to the account and its files.

Send only the public key (one line, as in a `.pub` file). Never ask the user for, send or
show a private key. Only ssh-ed25519, ecdsa-sha2-nistp256 and ssh-rsa of at least 3072 bits
are accepted; DSA keys and shorter RSA keys are refused. Logging in with the key also needs
SSH access to be on: check `Get SSH access status`.

Returns 422 when the key is not a valid or strong enough public key, when the account
already has the same key or a key with the same name, on free trial plans, when the account
is disabled and for demo accounts. Returns 404 when the hosting account does not exist or
does not belong to the customer. Adding and deleting keys share one limit of 10 calls per
minute per API client (429 above that).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_ssh_add_ssh_key_request import HostingV1SshAddSshKeyRequest
from hostinger_api.models.hosting_v1_ssh_ssh_key_resource import HostingV1SshSshKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    hosting_v1_ssh_add_ssh_key_request = hostinger_api.HostingV1SshAddSshKeyRequest() # HostingV1SshAddSshKeyRequest | 

    try:
        # Add SSH key
        api_response = api_instance.add_ssh_key_v1(username, hosting_v1_ssh_add_ssh_key_request)
        print("The response of HostingSSHApi->add_ssh_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->add_ssh_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **hosting_v1_ssh_add_ssh_key_request** | [**HostingV1SshAddSshKeyRequest**](HostingV1SshAddSshKeyRequest.md)|  | 

### Return type

[**HostingV1SshSshKeyResource**](HostingV1SshSshKeyResource.md)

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

# **delete_ssh_key_v1**
> CommonSuccessEmptyResource delete_ssh_key_v1(username, name)

Delete SSH key

Removes an SSH public key from the hosting account, so it can no longer log in over SSH and
SFTP. Confirm with the user before calling it, because anyone using that key, including the
user, loses access with it.

Identify the key with the required `name` query parameter, exactly as returned by
`List SSH keys`. When no key has that name the call succeeds and changes nothing, so list
the keys first.

Returns 422 on free trial plans and for demo accounts. Returns 404 when the hosting account
does not exist or does not belong to the customer. Adding and deleting keys share one limit
of 10 calls per minute per API client (429 above that).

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
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    name = 'laptop' # str | Name of the key to delete, exactly as returned by `List SSH keys`.

    try:
        # Delete SSH key
        api_response = api_instance.delete_ssh_key_v1(username, name)
        print("The response of HostingSSHApi->delete_ssh_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->delete_ssh_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **name** | **str**| Name of the key to delete, exactly as returned by &#x60;List SSH keys&#x60;. | 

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
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disable_ssh_access_v1**
> CommonSuccessEmptyResource disable_ssh_access_v1(username)

Disable SSH access

Turns off SSH access for the hosting account. SSH and SFTP logins to the account and
running commands on it stop working until SSH is turned on again. Confirm with the user
before calling it, because their own SSH and SFTP connections stop working too.

Check `Get SSH access status` first and skip the call when SSH is already off: a repeated
call succeeds and applies the setting again. Turning SSH off closes an open terminal in
hPanel.

Returns 422 on free trial plans and for demo accounts. Returns 404 when the hosting account
does not exist or does not belong to the customer. Enabling and disabling share one limit
of 10 calls per minute per API client (429 above that).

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
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # Disable SSH access
        api_response = api_instance.disable_ssh_access_v1(username)
        print("The response of HostingSSHApi->disable_ssh_access_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->disable_ssh_access_v1: %s\n" % e)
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
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enable_ssh_access_v1**
> CommonSuccessEmptyResource enable_ssh_access_v1(username)

Enable SSH access

Turns on SSH access for the hosting account. It allows SSH and SFTP logins to the account
from the internet and running commands on it, and it stays on until it is turned off with
`Disable SSH access` or in hPanel. Confirm with the user before calling it.

Check `Get SSH access status` first and skip the call when SSH is already on: a repeated
call succeeds and applies the setting again. Turning SSH on closes an open terminal in
hPanel.

Returns 422 when the hosting plan has no SSH access, on free trial plans, when the account
is disabled and for demo accounts. Returns 404 when the hosting account does not exist or
does not belong to the customer. Enabling and disabling share one limit of 10 calls per
minute per API client (429 above that).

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
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # Enable SSH access
        api_response = api_instance.enable_ssh_access_v1(username)
        print("The response of HostingSSHApi->enable_ssh_access_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->enable_ssh_access_v1: %s\n" % e)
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
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ssh_access_status_v1**
> HostingV1SshSshStatusResource get_ssh_access_status_v1(username)

Get SSH access status

Returns whether SSH access is turned on for the hosting account. While it is off, SSH and
SFTP logins to the account and running commands on it do not work.

Use `Enable SSH access` and `Disable SSH access` to change it. Returns 404 when the hosting
account does not exist or does not belong to the customer.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_ssh_ssh_status_resource import HostingV1SshSshStatusResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # Get SSH access status
        api_response = api_instance.get_ssh_access_status_v1(username)
        print("The response of HostingSSHApi->get_ssh_access_status_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->get_ssh_access_status_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 

### Return type

[**HostingV1SshSshStatusResource**](HostingV1SshSshStatusResource.md)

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

# **list_ssh_keys_v1**
> List[HostingV1SshSshKeyResource] list_ssh_keys_v1(username)

List SSH keys

Lists the SSH public keys that can log in to the hosting account over SSH and SFTP, with the
name each key is deleted by. These are login keys for the account, not the deploy key of
`Get Git SSH public key`.

Keys found on the server that were not added through hPanel or the API are listed too,
named `Default-1`, `Default-2` and so on, with `created_at` null. Logging in with a key also
needs SSH access to be on: check `Get SSH access status`.

Returns 404 when the hosting account does not exist or does not belong to the customer.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_ssh_ssh_key_resource import HostingV1SshSshKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingSSHApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # List SSH keys
        api_response = api_instance.list_ssh_keys_v1(username)
        print("The response of HostingSSHApi->list_ssh_keys_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingSSHApi->list_ssh_keys_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 

### Return type

[**List[HostingV1SshSshKeyResource]**](HostingV1SshSshKeyResource.md)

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

