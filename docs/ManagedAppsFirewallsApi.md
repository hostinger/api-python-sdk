# hostinger_api.ManagedAppsFirewallsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_firewall_on_virtual_machine_v1**](ManagedAppsFirewallsApi.md#activate_firewall_on_virtual_machine_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/enable | Activate firewall on virtual machine
[**add_firewall_rule_v1**](ManagedAppsFirewallsApi.md#add_firewall_rule_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules | Add firewall rule
[**create_firewall_v1**](ManagedAppsFirewallsApi.md#create_firewall_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | Create firewall
[**deactivate_firewall_on_virtual_machine_v1**](ManagedAppsFirewallsApi.md#deactivate_firewall_on_virtual_machine_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/disable | Deactivate firewall on virtual machine
[**edit_firewall_rule_v1**](ManagedAppsFirewallsApi.md#edit_firewall_rule_v1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Edit firewall rule
[**list_firewalls_v1**](ManagedAppsFirewallsApi.md#list_firewalls_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | List firewalls
[**remove_firewall_rule_v1**](ManagedAppsFirewallsApi.md#remove_firewall_rule_v1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Remove firewall rule
[**remove_firewall_v1**](ManagedAppsFirewallsApi.md#remove_firewall_v1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Remove firewall
[**rename_firewall_v1**](ManagedAppsFirewallsApi.md#rename_firewall_v1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Rename firewall
[**sync_firewalls_v1**](ManagedAppsFirewallsApi.md#sync_firewalls_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/sync | Sync firewalls


# **activate_firewall_on_virtual_machine_v1**
> ManagedAppsV1ActionActionResource activate_firewall_on_virtual_machine_v1(virtual_machine_id, firewall_id)

Activate firewall on virtual machine

Activate a firewall of a Managed apps virtual machine and apply its rules. From then on, inbound traffic that no
rule allows is dropped; **a firewall without rules blocks all inbound traffic**, including the app's web
address. The virtual machine must be running or stopped.

Returns the action that applies the rules. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID

    try:
        # Activate firewall on virtual machine
        api_response = api_instance.activate_firewall_on_virtual_machine_v1(virtual_machine_id, firewall_id)
        print("The response of ManagedAppsFirewallsApi->activate_firewall_on_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->activate_firewall_on_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_firewall_rule_v1**
> ManagedAppsV1FirewallFirewallResource add_firewall_rule_v1(virtual_machine_id, firewall_id, managed_apps_v1_firewall_rule_store_request)

Add firewall rule

Add an allow rule to a firewall of a Managed apps virtual machine, up to 100 rules. On an enabled firewall the
rule is not applied until you sync the firewalls.

Returns the firewall with its rules.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.models.managed_apps_v1_firewall_rule_store_request import ManagedAppsV1FirewallRuleStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID
    managed_apps_v1_firewall_rule_store_request = hostinger_api.ManagedAppsV1FirewallRuleStoreRequest() # ManagedAppsV1FirewallRuleStoreRequest | 

    try:
        # Add firewall rule
        api_response = api_instance.add_firewall_rule_v1(virtual_machine_id, firewall_id, managed_apps_v1_firewall_rule_store_request)
        print("The response of ManagedAppsFirewallsApi->add_firewall_rule_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->add_firewall_rule_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 
 **managed_apps_v1_firewall_rule_store_request** | [**ManagedAppsV1FirewallRuleStoreRequest**](ManagedAppsV1FirewallRuleStoreRequest.md)|  | 

### Return type

[**ManagedAppsV1FirewallFirewallResource**](ManagedAppsV1FirewallFirewallResource.md)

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

# **create_firewall_v1**
> ManagedAppsV1FirewallFirewallResource create_firewall_v1(virtual_machine_id, managed_apps_v1_firewall_store_request)

Create firewall

Create a firewall on a Managed apps virtual machine. The firewall starts disabled and without rules. A virtual
machine can have one firewall.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.models.managed_apps_v1_firewall_store_request import ManagedAppsV1FirewallStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    managed_apps_v1_firewall_store_request = hostinger_api.ManagedAppsV1FirewallStoreRequest() # ManagedAppsV1FirewallStoreRequest | 

    try:
        # Create firewall
        api_response = api_instance.create_firewall_v1(virtual_machine_id, managed_apps_v1_firewall_store_request)
        print("The response of ManagedAppsFirewallsApi->create_firewall_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->create_firewall_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_firewall_store_request** | [**ManagedAppsV1FirewallStoreRequest**](ManagedAppsV1FirewallStoreRequest.md)|  | 

### Return type

[**ManagedAppsV1FirewallFirewallResource**](ManagedAppsV1FirewallFirewallResource.md)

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
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deactivate_firewall_on_virtual_machine_v1**
> ManagedAppsV1ActionActionResource deactivate_firewall_on_virtual_machine_v1(virtual_machine_id, firewall_id)

Deactivate firewall on virtual machine

Deactivate a firewall of a Managed apps virtual machine, keeping its rules. With every firewall deactivated, all
inbound traffic is allowed. The virtual machine must be running or stopped.

Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID

    try:
        # Deactivate firewall on virtual machine
        api_response = api_instance.deactivate_firewall_on_virtual_machine_v1(virtual_machine_id, firewall_id)
        print("The response of ManagedAppsFirewallsApi->deactivate_firewall_on_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->deactivate_firewall_on_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_firewall_rule_v1**
> ManagedAppsV1FirewallFirewallResource edit_firewall_rule_v1(virtual_machine_id, firewall_id, rule_id, managed_apps_v1_firewall_rule_store_request)

Edit firewall rule

Replace a rule of a firewall of a Managed apps virtual machine. On an enabled firewall the change is not
applied until you sync the firewalls.

Returns the firewall with its rules.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.models.managed_apps_v1_firewall_rule_store_request import ManagedAppsV1FirewallRuleStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID
    rule_id = 12 # int | Firewall rule ID
    managed_apps_v1_firewall_rule_store_request = hostinger_api.ManagedAppsV1FirewallRuleStoreRequest() # ManagedAppsV1FirewallRuleStoreRequest | 

    try:
        # Edit firewall rule
        api_response = api_instance.edit_firewall_rule_v1(virtual_machine_id, firewall_id, rule_id, managed_apps_v1_firewall_rule_store_request)
        print("The response of ManagedAppsFirewallsApi->edit_firewall_rule_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->edit_firewall_rule_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 
 **rule_id** | **int**| Firewall rule ID | 
 **managed_apps_v1_firewall_rule_store_request** | [**ManagedAppsV1FirewallRuleStoreRequest**](ManagedAppsV1FirewallRuleStoreRequest.md)|  | 

### Return type

[**ManagedAppsV1FirewallFirewallResource**](ManagedAppsV1FirewallFirewallResource.md)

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

# **list_firewalls_v1**
> List[ManagedAppsV1FirewallFirewallResource] list_firewalls_v1(virtual_machine_id)

List firewalls

Retrieve the firewalls of a Managed apps virtual machine with their rules.

While any firewall is enabled, inbound traffic that no rule of an enabled firewall allows is dropped: both
direct connections to the virtual machine and its web address.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # List firewalls
        api_response = api_instance.list_firewalls_v1(virtual_machine_id)
        print("The response of ManagedAppsFirewallsApi->list_firewalls_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->list_firewalls_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**List[ManagedAppsV1FirewallFirewallResource]**](ManagedAppsV1FirewallFirewallResource.md)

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

# **remove_firewall_rule_v1**
> ManagedAppsV1FirewallFirewallResource remove_firewall_rule_v1(virtual_machine_id, firewall_id, rule_id)

Remove firewall rule

Delete a rule of a firewall of a Managed apps virtual machine. **The rule cannot be restored.** On an enabled
firewall the change is not applied until you sync the firewalls.

Returns the firewall with its rules.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID
    rule_id = 12 # int | Firewall rule ID

    try:
        # Remove firewall rule
        api_response = api_instance.remove_firewall_rule_v1(virtual_machine_id, firewall_id, rule_id)
        print("The response of ManagedAppsFirewallsApi->remove_firewall_rule_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->remove_firewall_rule_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 
 **rule_id** | **int**| Firewall rule ID | 

### Return type

[**ManagedAppsV1FirewallFirewallResource**](ManagedAppsV1FirewallFirewallResource.md)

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

# **remove_firewall_v1**
> ManagedAppsV1ActionActionResource remove_firewall_v1(virtual_machine_id, firewall_id)

Remove firewall

Delete a firewall of a Managed apps virtual machine with all its rules, and apply the rules of the firewalls
left. **The firewall and its rules cannot be restored.** With no enabled firewall left, all inbound traffic is
allowed. The virtual machine must be running or stopped.

Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID

    try:
        # Remove firewall
        api_response = api_instance.remove_firewall_v1(virtual_machine_id, firewall_id)
        print("The response of ManagedAppsFirewallsApi->remove_firewall_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->remove_firewall_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rename_firewall_v1**
> ManagedAppsV1FirewallFirewallResource rename_firewall_v1(virtual_machine_id, firewall_id, managed_apps_v1_firewall_store_request)

Rename firewall

Rename a firewall of a Managed apps virtual machine.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource
from hostinger_api.models.managed_apps_v1_firewall_store_request import ManagedAppsV1FirewallStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    firewall_id = 3 # int | Firewall ID
    managed_apps_v1_firewall_store_request = hostinger_api.ManagedAppsV1FirewallStoreRequest() # ManagedAppsV1FirewallStoreRequest | 

    try:
        # Rename firewall
        api_response = api_instance.rename_firewall_v1(virtual_machine_id, firewall_id, managed_apps_v1_firewall_store_request)
        print("The response of ManagedAppsFirewallsApi->rename_firewall_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->rename_firewall_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **firewall_id** | **int**| Firewall ID | 
 **managed_apps_v1_firewall_store_request** | [**ManagedAppsV1FirewallStoreRequest**](ManagedAppsV1FirewallStoreRequest.md)|  | 

### Return type

[**ManagedAppsV1FirewallFirewallResource**](ManagedAppsV1FirewallFirewallResource.md)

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

# **sync_firewalls_v1**
> ManagedAppsV1ActionActionResource sync_firewalls_v1(virtual_machine_id)

Sync firewalls

Apply the current rules of every enabled firewall of a Managed apps virtual machine, after rule changes left a
firewall not synced. The virtual machine must be running or stopped.

Returns the sync action. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsFirewallsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Sync firewalls
        api_response = api_instance.sync_firewalls_v1(virtual_machine_id)
        print("The response of ManagedAppsFirewallsApi->sync_firewalls_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsFirewallsApi->sync_firewalls_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

