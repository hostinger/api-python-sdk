# hostinger_api.ReachAutomationsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_automation_step_v1**](ReachAutomationsApi.md#add_automation_step_v1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | Add automation step
[**change_automation_status_v1**](ReachAutomationsApi.md#change_automation_status_v1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/status | Change automation status
[**create_automation_v1**](ReachAutomationsApi.md#create_automation_v1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations | Create automation
[**delete_automation_step_v1**](ReachAutomationsApi.md#delete_automation_step_v1) | **DELETE** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Delete automation step
[**get_automation_details_v1**](ReachAutomationsApi.md#get_automation_details_v1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid} | Get automation details
[**list_automation_steps_v1**](ReachAutomationsApi.md#list_automation_steps_v1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | List automation steps
[**list_automations_v1**](ReachAutomationsApi.md#list_automations_v1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations | List automations
[**update_automation_step_v1**](ReachAutomationsApi.md#update_automation_step_v1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Update automation step


# **add_automation_step_v1**
> ReachV1AutomationsStepsAutomationStepResource add_automation_step_v1(profile_uuid, automation_uuid, reach_v1_automations_steps_store_request)

Add automation step

Add a step to the workflow of an automation and get the new step back.

Start an empty workflow with its `trigger` step, sent without `parent_uuid`; an automation has one
trigger, so a second one is refused with 422 (change it with the update automation step operation).
Attach each following step to the step it follows with `parent_uuid`, the `uuid` returned for that
step; after a `decision` step also send `branch`, otherwise 422. Steps can only be added while the
automation is not `active`, otherwise the request is refused with 409: pause it first with the change
automation status operation, make the changes, then set it back to `active`. A `type` and
`value` that do not belong together are refused with 422.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_v1_automations_steps_automation_step_resource import ReachV1AutomationsStepsAutomationStepResource
from hostinger_api.models.reach_v1_automations_steps_store_request import ReachV1AutomationsStepsStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter
    reach_v1_automations_steps_store_request = hostinger_api.ReachV1AutomationsStepsStoreRequest() # ReachV1AutomationsStepsStoreRequest | 

    try:
        # Add automation step
        api_response = api_instance.add_automation_step_v1(profile_uuid, automation_uuid, reach_v1_automations_steps_store_request)
        print("The response of ReachAutomationsApi->add_automation_step_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->add_automation_step_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 
 **reach_v1_automations_steps_store_request** | [**ReachV1AutomationsStepsStoreRequest**](ReachV1AutomationsStepsStoreRequest.md)|  | 

### Return type

[**ReachV1AutomationsStepsAutomationStepResource**](ReachV1AutomationsStepsAutomationStepResource.md)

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
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **change_automation_status_v1**
> CommonSuccessEmptyResource change_automation_status_v1(profile_uuid, automation_uuid, reach_v1_automations_update_status_request)

Change automation status

Turn an automation on, pause it, or move it back to draft.

Setting `active` starts sending real email to every contact who hits the trigger from then on, counted
against the plan's email limits, and email already sent cannot be taken back. Confirm with the user
before turning an automation on. Contacts who matched before activation are not added. Activation needs
a connected sending domain, a trigger step and a sender email and template on every `send_email` step,
otherwise it is refused with 422 naming what is missing. Pausing is undone by setting `active` again.
Steps can only be added, edited or deleted while the automation is not `active`: pause it, change the
steps, then set `active` again.
Plans without automation activation get 402 for every status, pausing included. Get the automation
afterwards to read its new status.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.reach_v1_automations_update_status_request import ReachV1AutomationsUpdateStatusRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter
    reach_v1_automations_update_status_request = hostinger_api.ReachV1AutomationsUpdateStatusRequest() # ReachV1AutomationsUpdateStatusRequest | 

    try:
        # Change automation status
        api_response = api_instance.change_automation_status_v1(profile_uuid, automation_uuid, reach_v1_automations_update_status_request)
        print("The response of ReachAutomationsApi->change_automation_status_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->change_automation_status_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 
 **reach_v1_automations_update_status_request** | [**ReachV1AutomationsUpdateStatusRequest**](ReachV1AutomationsUpdateStatusRequest.md)|  | 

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
**404** | Error response |  -  |
**402** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_automation_v1**
> ReachV1AutomationsAutomationResource create_automation_v1(profile_uuid, reach_v1_automations_store_request)

Create automation

Create an automation in a profile. It is saved as a `draft`, so it sends nothing.

Every `type` other than `custom` comes with its whole workflow built from a template (for example
`welcome` is a new-contact trigger followed by one email): list its steps, set each email step's
sender, template and subject with the update automation step operation, then turn it on with the
change automation status operation. A `custom` automation starts with no steps: add them with the add
automation step operation, the trigger first. `ecommerce_*` types return 404 when the profile has no
connected store.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_v1_automations_automation_resource import ReachV1AutomationsAutomationResource
from hostinger_api.models.reach_v1_automations_store_request import ReachV1AutomationsStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    reach_v1_automations_store_request = hostinger_api.ReachV1AutomationsStoreRequest() # ReachV1AutomationsStoreRequest | 

    try:
        # Create automation
        api_response = api_instance.create_automation_v1(profile_uuid, reach_v1_automations_store_request)
        print("The response of ReachAutomationsApi->create_automation_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->create_automation_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **reach_v1_automations_store_request** | [**ReachV1AutomationsStoreRequest**](ReachV1AutomationsStoreRequest.md)|  | 

### Return type

[**ReachV1AutomationsAutomationResource**](ReachV1AutomationsAutomationResource.md)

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

# **delete_automation_step_v1**
> CommonSuccessEmptyResource delete_automation_step_v1(profile_uuid, automation_uuid, step_uuid)

Delete automation step

Permanently delete one step from the workflow of an automation. This cannot be undone, so confirm with
the user first.

Deleting a `decision` step also deletes every step in both of its branches, and the step that followed
the deleted one is attached to its parent. Steps can only be deleted while the automation is not
`active`, otherwise the request is refused with 409: pause it first with the change automation status
operation, make the changes, then set it back to `active`. The trigger step cannot be deleted (422):
change it with the update automation step operation instead.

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
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter
    step_uuid = '2080cc86-e026-4f7b-9598-d4132f8c7c2f' # str | Automation step uuid parameter. List the automation steps to find it.

    try:
        # Delete automation step
        api_response = api_instance.delete_automation_step_v1(profile_uuid, automation_uuid, step_uuid)
        print("The response of ReachAutomationsApi->delete_automation_step_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->delete_automation_step_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 
 **step_uuid** | **str**| Automation step uuid parameter. List the automation steps to find it. | 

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
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_automation_details_v1**
> ReachV1AutomationsAutomationResource get_automation_details_v1(profile_uuid, automation_uuid)

Get automation details

Get a single automation with the counts of contacts that entered it, are moving through it,
finished it or failed on the way.

This describes the automation itself. To see the workflow it runs, use the steps endpoint. To turn
it on or pause it, use the change automation status operation.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_v1_automations_automation_resource import ReachV1AutomationsAutomationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter

    try:
        # Get automation details
        api_response = api_instance.get_automation_details_v1(profile_uuid, automation_uuid)
        print("The response of ReachAutomationsApi->get_automation_details_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->get_automation_details_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 

### Return type

[**ReachV1AutomationsAutomationResource**](ReachV1AutomationsAutomationResource.md)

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

# **list_automation_steps_v1**
> List[ReachV1AutomationsStepsAutomationStepResource] list_automation_steps_v1(profile_uuid, automation_uuid)

List automation steps

Get the workflow of an automation as a flat list of steps.

The steps form a tree rather than a straight line: follow `parent_uuid` to reconstruct the
branches, and use `step_order` to order the steps that share a parent. An automation with no
steps yet returns an empty list. Change the workflow with the add, update and delete automation
step operations.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_v1_automations_steps_automation_step_resource import ReachV1AutomationsStepsAutomationStepResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter

    try:
        # List automation steps
        api_response = api_instance.list_automation_steps_v1(profile_uuid, automation_uuid)
        print("The response of ReachAutomationsApi->list_automation_steps_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->list_automation_steps_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 

### Return type

[**List[ReachV1AutomationsStepsAutomationStepResource]**](ReachV1AutomationsStepsAutomationStepResource.md)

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

# **list_automations_v1**
> ReachListAutomationsV1200Response list_automations_v1(profile_uuid, status=status, sort_direction=sort_direction, page=page, per_page=per_page)

List automations

Get a paginated list of the automations in a profile.

Every automation comes with the counts of contacts that entered it, are moving through it,
finished it or failed on the way. Those counts describe the contact journey and are not
email engagement metrics - for opens, clicks and unsubscribes use the campaign statistics
endpoint instead.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_list_automations_v1200_response import ReachListAutomationsV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    status = 'active' # str | Filter automations by status.  There is no `completed` status. An automation that has finished for every contact still reports `active`. (optional)
    sort_direction = 'desc' # str | Order automations by creation date. Newest first unless set to `asc`. (optional)
    page = 1 # int | Page number (optional)
    per_page = 25 # int | Number of items per page (optional) (default to 25)

    try:
        # List automations
        api_response = api_instance.list_automations_v1(profile_uuid, status=status, sort_direction=sort_direction, page=page, per_page=per_page)
        print("The response of ReachAutomationsApi->list_automations_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->list_automations_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **status** | **str**| Filter automations by status.  There is no &#x60;completed&#x60; status. An automation that has finished for every contact still reports &#x60;active&#x60;. | [optional] 
 **sort_direction** | **str**| Order automations by creation date. Newest first unless set to &#x60;asc&#x60;. | [optional] 
 **page** | **int**| Page number | [optional] 
 **per_page** | **int**| Number of items per page | [optional] [default to 25]

### Return type

[**ReachListAutomationsV1200Response**](ReachListAutomationsV1200Response.md)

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

# **update_automation_step_v1**
> ReachV1AutomationsStepsAutomationStepResource update_automation_step_v1(profile_uuid, automation_uuid, step_uuid, reach_v1_automations_steps_update_request)

Update automation step

Change the value or configuration of one step and get the updated step back.

`step_config` is merged into the current configuration, so send only the keys to change. A `decision`
step keeps `yes_uuid` and `no_uuid` unless sent; a new `condition_type`, or a `preset`, replaces its
conditions, `campaign_uuid` and `step_uuid` replace each other, and `email_engagement` resets `logic`
to `and` unless sent. Changing `value` must keep
the step type (a trigger stays a trigger, otherwise 422) and replaces the whole configuration; a step
cannot become a `send_email` step this way (422), so delete it and add a new one. For a `send_email`
step you usually set `step_config.params.sender_email`, `template_uuid`, `subject` and `sender_name`;
the step always edits its own email, so a `campaign_uuid` is ignored. Steps can only be edited while
the automation is not `active`, otherwise the request is refused with 409: pause it first with the
change automation status operation, make the changes, then set it back to `active`. The step stays
where it is in the workflow: to move it, delete it and add it again.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.reach_v1_automations_steps_automation_step_resource import ReachV1AutomationsStepsAutomationStepResource
from hostinger_api.models.reach_v1_automations_steps_update_request import ReachV1AutomationsStepsUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ReachAutomationsApi(api_client)
    profile_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Profile uuid parameter
    automation_uuid = '550e8400-e09b-41d4-a716-400055000000' # str | Automation uuid parameter
    step_uuid = '2080cc86-e026-4f7b-9598-d4132f8c7c2f' # str | Automation step uuid parameter. List the automation steps to find it.
    reach_v1_automations_steps_update_request = hostinger_api.ReachV1AutomationsStepsUpdateRequest() # ReachV1AutomationsStepsUpdateRequest | 

    try:
        # Update automation step
        api_response = api_instance.update_automation_step_v1(profile_uuid, automation_uuid, step_uuid, reach_v1_automations_steps_update_request)
        print("The response of ReachAutomationsApi->update_automation_step_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReachAutomationsApi->update_automation_step_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_uuid** | **str**| Profile uuid parameter | 
 **automation_uuid** | **str**| Automation uuid parameter | 
 **step_uuid** | **str**| Automation step uuid parameter. List the automation steps to find it. | 
 **reach_v1_automations_steps_update_request** | [**ReachV1AutomationsStepsUpdateRequest**](ReachV1AutomationsStepsUpdateRequest.md)|  | 

### Return type

[**ReachV1AutomationsStepsAutomationStepResource**](ReachV1AutomationsStepsAutomationStepResource.md)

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
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

