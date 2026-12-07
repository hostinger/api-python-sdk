# HostingV1JobsJobResourceError

Why the operation failed, `null` unless `status` is `failed`

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Human-readable reason | 

## Example

```python
from hostinger_api.models.hosting_v1_jobs_job_resource_error import HostingV1JobsJobResourceError

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1JobsJobResourceError from a JSON string
hosting_v1_jobs_job_resource_error_instance = HostingV1JobsJobResourceError.from_json(json)
# print the JSON string representation of the object
print(HostingV1JobsJobResourceError.to_json())

# convert the object into a dict
hosting_v1_jobs_job_resource_error_dict = hosting_v1_jobs_job_resource_error_instance.to_dict()
# create an instance of HostingV1JobsJobResourceError from a dict
hosting_v1_jobs_job_resource_error_from_dict = HostingV1JobsJobResourceError.from_dict(hosting_v1_jobs_job_resource_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


