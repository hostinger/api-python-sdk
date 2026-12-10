# hostinger_api.ManagedAppsSSHKeysApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_ssh_keys_to_virtual_machine_v1**](ManagedAppsSSHKeysApi.md#add_ssh_keys_to_virtual_machine_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Add SSH keys to virtual machine
[**list_ssh_keys_on_virtual_machine_v1**](ManagedAppsSSHKeysApi.md#list_ssh_keys_on_virtual_machine_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | List SSH keys on virtual machine
[**remove_ssh_keys_from_virtual_machine_v1**](ManagedAppsSSHKeysApi.md#remove_ssh_keys_from_virtual_machine_v1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Remove SSH keys from virtual machine


# **add_ssh_keys_to_virtual_machine_v1**
> List[ManagedAppsV1SshKeySshKeyResource] add_ssh_keys_to_virtual_machine_v1(virtual_machine_id, managed_apps_v1_ssh_key_store_request)

Add SSH keys to virtual machine

Add SSH public keys to the `root` user of a Managed apps virtual machine, so their owners can log in with
`ssh root@<IP address>`. Adding a key grants root access, right away. Adding a key that is already there
replaces its comment. If any key is invalid, nothing is added. RSA and DSA keys are refused. The virtual
machine must be running.

Returns every SSH key on the virtual machine after the change.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_ssh_key_ssh_key_resource import ManagedAppsV1SshKeySshKeyResource
from hostinger_api.models.managed_apps_v1_ssh_key_store_request import ManagedAppsV1SshKeyStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsSSHKeysApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    managed_apps_v1_ssh_key_store_request = hostinger_api.ManagedAppsV1SshKeyStoreRequest() # ManagedAppsV1SshKeyStoreRequest | 

    try:
        # Add SSH keys to virtual machine
        api_response = api_instance.add_ssh_keys_to_virtual_machine_v1(virtual_machine_id, managed_apps_v1_ssh_key_store_request)
        print("The response of ManagedAppsSSHKeysApi->add_ssh_keys_to_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSSHKeysApi->add_ssh_keys_to_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_ssh_key_store_request** | [**ManagedAppsV1SshKeyStoreRequest**](ManagedAppsV1SshKeyStoreRequest.md)|  | 

### Return type

[**List[ManagedAppsV1SshKeySshKeyResource]**](ManagedAppsV1SshKeySshKeyResource.md)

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

# **list_ssh_keys_on_virtual_machine_v1**
> List[ManagedAppsV1SshKeySshKeyResource] list_ssh_keys_on_virtual_machine_v1(virtual_machine_id)

List SSH keys on virtual machine

Retrieve the SSH public keys that can log in as `root` on a Managed apps virtual machine, read from the virtual
machine itself. Keys added by hand inside the virtual machine are listed too. The virtual machine must be
running.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_ssh_key_ssh_key_resource import ManagedAppsV1SshKeySshKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsSSHKeysApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # List SSH keys on virtual machine
        api_response = api_instance.list_ssh_keys_on_virtual_machine_v1(virtual_machine_id)
        print("The response of ManagedAppsSSHKeysApi->list_ssh_keys_on_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSSHKeysApi->list_ssh_keys_on_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**List[ManagedAppsV1SshKeySshKeyResource]**](ManagedAppsV1SshKeySshKeyResource.md)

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

# **remove_ssh_keys_from_virtual_machine_v1**
> List[ManagedAppsV1SshKeySshKeyResource] remove_ssh_keys_from_virtual_machine_v1(virtual_machine_id, managed_apps_v1_ssh_key_destroy_request)

Remove SSH keys from virtual machine

Remove SSH public keys from the `root` user of a Managed apps virtual machine, so they can no longer log in. The
change is immediate and cannot be undone; add the key again to restore access. Removing a key that is not there
changes nothing. The virtual machine must be running.

Returns every SSH key left on the virtual machine.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_ssh_key_destroy_request import ManagedAppsV1SshKeyDestroyRequest
from hostinger_api.models.managed_apps_v1_ssh_key_ssh_key_resource import ManagedAppsV1SshKeySshKeyResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsSSHKeysApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    managed_apps_v1_ssh_key_destroy_request = hostinger_api.ManagedAppsV1SshKeyDestroyRequest() # ManagedAppsV1SshKeyDestroyRequest | 

    try:
        # Remove SSH keys from virtual machine
        api_response = api_instance.remove_ssh_keys_from_virtual_machine_v1(virtual_machine_id, managed_apps_v1_ssh_key_destroy_request)
        print("The response of ManagedAppsSSHKeysApi->remove_ssh_keys_from_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSSHKeysApi->remove_ssh_keys_from_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_ssh_key_destroy_request** | [**ManagedAppsV1SshKeyDestroyRequest**](ManagedAppsV1SshKeyDestroyRequest.md)|  | 

### Return type

[**List[ManagedAppsV1SshKeySshKeyResource]**](ManagedAppsV1SshKeySshKeyResource.md)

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

