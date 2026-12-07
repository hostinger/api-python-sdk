# hostinger_api.HostingJobsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_job_status_v1**](HostingJobsApi.md#get_job_status_v1) | **GET** /api/hosting/v1/jobs/{job_id} | Get job status


# **get_job_status_v1**
> HostingV1JobsJobResource get_job_status_v1(job_id)

Get job status

Get the status of a queued operation by its `job_id`. An endpoint that queues an
operation, such as `Update WordPress core` or `Toggle maintenance mode`, returns the
`job_id` in its 202 response, or in its 409 response when the same operation is already
queued or running.

`status` moves from `queued` to `running`, then ends as `succeeded` or `failed`. Poll
every few seconds until it is `succeeded` or `failed`. A `failed` job carries the reason
in `error.message`.

The status stays available for a limited time after the operation finishes. After that,
and for an unknown job ID, the endpoint returns 404.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_jobs_job_resource import HostingV1JobsJobResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingJobsApi(api_client)
    job_id = '01920f3e-7c4b-7a1e-9f3d-2b6c8e4a1d57' # str | Job ID returned when the operation was started

    try:
        # Get job status
        api_response = api_instance.get_job_status_v1(job_id)
        print("The response of HostingJobsApi->get_job_status_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingJobsApi->get_job_status_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **job_id** | **str**| Job ID returned when the operation was started | 

### Return type

[**HostingV1JobsJobResource**](HostingV1JobsJobResource.md)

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

