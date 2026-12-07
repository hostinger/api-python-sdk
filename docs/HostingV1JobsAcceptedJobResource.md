# HostingV1JobsAcceptedJobResource

Operation that was queued and runs in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**job_id** | **str** | Job ID (UUID) used to poll GET /api/hosting/v1/jobs/{job_id} for the status | 

## Example

```python
from hostinger_api.models.hosting_v1_jobs_accepted_job_resource import HostingV1JobsAcceptedJobResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1JobsAcceptedJobResource from a JSON string
hosting_v1_jobs_accepted_job_resource_instance = HostingV1JobsAcceptedJobResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1JobsAcceptedJobResource.to_json())

# convert the object into a dict
hosting_v1_jobs_accepted_job_resource_dict = hosting_v1_jobs_accepted_job_resource_instance.to_dict()
# create an instance of HostingV1JobsAcceptedJobResource from a dict
hosting_v1_jobs_accepted_job_resource_from_dict = HostingV1JobsAcceptedJobResource.from_dict(hosting_v1_jobs_accepted_job_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


