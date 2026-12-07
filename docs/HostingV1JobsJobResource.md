# HostingV1JobsJobResource

State of a queued operation, such as a WordPress core update or a maintenance mode change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Job ID (UUID) returned when the operation was started | 
**operation_name** | **str** | Operation the job performs, such as &#x60;wordpress.core.update&#x60; or &#x60;wordpress.maintenance.enable&#x60;. More operations may be added. | 
**status** | **str** | &#x60;queued&#x60; until the job starts, then &#x60;running&#x60;. &#x60;succeeded&#x60; and &#x60;failed&#x60; are final. | 
**error** | [**HostingV1JobsJobResourceError**](HostingV1JobsJobResourceError.md) |  | 
**created_at** | **datetime** | When the operation was started | 
**updated_at** | **datetime** | When the status last changed | 

## Example

```python
from hostinger_api.models.hosting_v1_jobs_job_resource import HostingV1JobsJobResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1JobsJobResource from a JSON string
hosting_v1_jobs_job_resource_instance = HostingV1JobsJobResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1JobsJobResource.to_json())

# convert the object into a dict
hosting_v1_jobs_job_resource_dict = hosting_v1_jobs_job_resource_instance.to_dict()
# create an instance of HostingV1JobsJobResource from a dict
hosting_v1_jobs_job_resource_from_dict = HostingV1JobsJobResource.from_dict(hosting_v1_jobs_job_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


