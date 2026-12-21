# hostinger_api.AgencyHostingSSHApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_website_ssh_key_v1**](AgencyHostingSSHApi.md#add_website_ssh_key_v1) | **POST** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | Add website SSH key
[**delete_website_ssh_key_v1**](AgencyHostingSSHApi.md#delete_website_ssh_key_v1) | **DELETE** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys/{key_uuid} | Delete website SSH key
[**disable_website_ssh_password_v1**](AgencyHostingSSHApi.md#disable_website_ssh_password_v1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/disable | Disable website SSH password
[**enable_website_ssh_password_v1**](AgencyHostingSSHApi.md#enable_website_ssh_password_v1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/enable | Enable website SSH password
[**list_website_ssh_keys_v1**](AgencyHostingSSHApi.md#list_website_ssh_keys_v1) | **GET** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | List website SSH keys
[**set_website_remote_access_mode_v1**](AgencyHostingSSHApi.md#set_website_remote_access_mode_v1) | **PUT** /api/agency-hosting/v1/websites/{website_uid}/remote-access/mode | Set website remote access mode


# **add_website_ssh_key_v1**
> AgencyHostingV1WebsitesRemoteAccessSshKeyResource add_website_ssh_key_v1(website_uid, agency_hosting_v1_websites_remote_access_add_ssh_key_request)

Add website SSH key

Authorizes an SSH public key to connect to the Agency Plan website over SSH and SFTP without
a password, and returns the stored key. Confirm with the user before calling it, because
whoever holds the matching private key gets shell access to the website and its files.

Send only the public key (one line, as in a `.pub` file). Never ask the user for, send or
show a private key. Only ssh-ed25519, ecdsa-sha2-nistp256 and ssh-rsa of at least 3072 bits
are accepted. Connecting with the key also needs remote access to be on: check
`remote_access.mode` of `List Agency Plan websites`.

Returns 422 when the key is not a valid or strong enough public key, when the website
already has the same key or a key with the same name, or already has 10 keys. Returns 403
when the website is suspended or locked.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.agency_hosting_v1_websites_remote_access_add_ssh_key_request import AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest
from hostinger_api.models.agency_hosting_v1_websites_remote_access_ssh_key_resource import AgencyHostingV1WebsitesRemoteAccessSshKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID
    agency_hosting_v1_websites_remote_access_add_ssh_key_request = hostinger_api.AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest() # AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest | 

    try:
        # Add website SSH key
        api_response = api_instance.add_website_ssh_key_v1(website_uid, agency_hosting_v1_websites_remote_access_add_ssh_key_request)
        print("The response of AgencyHostingSSHApi->add_website_ssh_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->add_website_ssh_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 
 **agency_hosting_v1_websites_remote_access_add_ssh_key_request** | [**AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest**](AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest.md)|  | 

### Return type

[**AgencyHostingV1WebsitesRemoteAccessSshKeyResource**](AgencyHostingV1WebsitesRemoteAccessSshKeyResource.md)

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

# **delete_website_ssh_key_v1**
> CommonSuccessEmptyResource delete_website_ssh_key_v1(website_uid, key_uuid)

Delete website SSH key

Removes an SSH public key from the Agency Plan website, so it can no longer connect over SSH
and SFTP. The website's other keys keep working. Confirm with the user before calling it,
because anyone using that key, including the user, loses access with it.

Identify the key by its `uuid` from `List website SSH keys`. When the website has no key
with that `uuid` the call succeeds and changes nothing.

Returns 403 when the website is suspended or locked.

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
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID
    key_uuid = '01931d6f-68f5-7b72-8d9e-09c6e1e6aa0e' # str | UUID of the SSH key, as returned by `List website SSH keys`.

    try:
        # Delete website SSH key
        api_response = api_instance.delete_website_ssh_key_v1(website_uid, key_uuid)
        print("The response of AgencyHostingSSHApi->delete_website_ssh_key_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->delete_website_ssh_key_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 
 **key_uuid** | **str**| UUID of the SSH key, as returned by &#x60;List website SSH keys&#x60;. | 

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

# **disable_website_ssh_password_v1**
> CommonSuccessEmptyResource disable_website_ssh_password_v1(website_uid)

Disable website SSH password

Turns off SSH and SFTP password login for the Agency Plan website, so only its SSH keys can
connect. Remote access mode is not changed. Confirm with the user before calling it, because
anyone connecting with the password, including the user, loses access that way.

Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.

Returns 403 when the website is suspended or locked.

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
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID

    try:
        # Disable website SSH password
        api_response = api_instance.disable_website_ssh_password_v1(website_uid)
        print("The response of AgencyHostingSSHApi->disable_website_ssh_password_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->disable_website_ssh_password_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 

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

# **enable_website_ssh_password_v1**
> CommonSuccessEmptyResource enable_website_ssh_password_v1(website_uid, agency_hosting_v1_websites_remote_access_enable_ssh_password_request)

Enable website SSH password

Turns on SSH and SFTP password login for the Agency Plan website and sets the password.
SSH keys keep working alongside it. Confirm with the user before calling it: prefer SSH
keys, and ask the user to type the password rather than making one up.

Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.

Returns 422 when the password is too weak or remote access mode is `off`. Returns 403 when
the website is suspended or locked.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.agency_hosting_v1_websites_remote_access_enable_ssh_password_request import AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest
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
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID
    agency_hosting_v1_websites_remote_access_enable_ssh_password_request = hostinger_api.AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest() # AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest | 

    try:
        # Enable website SSH password
        api_response = api_instance.enable_website_ssh_password_v1(website_uid, agency_hosting_v1_websites_remote_access_enable_ssh_password_request)
        print("The response of AgencyHostingSSHApi->enable_website_ssh_password_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->enable_website_ssh_password_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 
 **agency_hosting_v1_websites_remote_access_enable_ssh_password_request** | [**AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest**](AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest.md)|  | 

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

# **list_website_ssh_keys_v1**
> AgencyHostingListWebsiteSSHKeysV1200Response list_website_ssh_keys_v1(website_uid, page=page, per_page=per_page)

List website SSH keys

Lists the SSH public keys that can connect to the Agency Plan website over SSH and SFTP,
with the name, SHA256 fingerprint and `uuid` each key is deleted by. The public key itself
is never returned.

Connecting with a key also needs remote access to be on: `remote_access.mode` of
`List Agency Plan websites` must not be `off`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.agency_hosting_list_website_ssh_keys_v1200_response import AgencyHostingListWebsiteSSHKeysV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID
    page = 1 # int | Page number (optional)
    per_page = 25 # int | Number of items per page (optional) (default to 25)

    try:
        # List website SSH keys
        api_response = api_instance.list_website_ssh_keys_v1(website_uid, page=page, per_page=per_page)
        print("The response of AgencyHostingSSHApi->list_website_ssh_keys_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->list_website_ssh_keys_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 
 **page** | **int**| Page number | [optional] 
 **per_page** | **int**| Number of items per page | [optional] [default to 25]

### Return type

[**AgencyHostingListWebsiteSSHKeysV1200Response**](AgencyHostingListWebsiteSSHKeysV1200Response.md)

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

# **set_website_remote_access_mode_v1**
> CommonSuccessEmptyResource set_website_remote_access_mode_v1(website_uid, agency_hosting_v1_websites_remote_access_set_remote_access_mode_request)

Set website remote access mode

Sets how the Agency Plan website can be reached remotely: `off` closes SSH and SFTP,
`sftp_only` allows file transfer only, and `ssh_and_sftp` allows shell and file transfer.
Use `off` to close remote access once a deployment is done.

The current mode is `remote_access.mode` of `List Agency Plan websites`, so you can find
websites left open and close them one by one. Setting the mode a website already has
succeeds. Confirm with the user before turning access off, because their own SSH and SFTP
connections stop working too. The SSH password setting is kept, so turning remote access
back on restores it.

Returns 403 when the website is suspended or locked.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.agency_hosting_v1_websites_remote_access_set_remote_access_mode_request import AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest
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
    api_instance = hostinger_api.AgencyHostingSSHApi(api_client)
    website_uid = 'zpwlGlp19' # str | Agency Plan website UID
    agency_hosting_v1_websites_remote_access_set_remote_access_mode_request = hostinger_api.AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest() # AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest | 

    try:
        # Set website remote access mode
        api_response = api_instance.set_website_remote_access_mode_v1(website_uid, agency_hosting_v1_websites_remote_access_set_remote_access_mode_request)
        print("The response of AgencyHostingSSHApi->set_website_remote_access_mode_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AgencyHostingSSHApi->set_website_remote_access_mode_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **website_uid** | **str**| Agency Plan website UID | 
 **agency_hosting_v1_websites_remote_access_set_remote_access_mode_request** | [**AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest**](AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest.md)|  | 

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

