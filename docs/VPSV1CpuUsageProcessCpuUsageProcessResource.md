# VPSV1CpuUsageProcessCpuUsageProcessResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**command** | **str** | Process command line, truncated when long | [optional] 
**percentage** | **float** | CPU usage of the process in percent when the snapshot was recorded | [optional] 
**created_at** | **datetime** | When the snapshot was recorded (minute precision). Processes sharing this value belong to the same snapshot. | [optional] 

## Example

```python
from hostinger_api.models.vpsv1_cpu_usage_process_cpu_usage_process_resource import VPSV1CpuUsageProcessCpuUsageProcessResource

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV1CpuUsageProcessCpuUsageProcessResource from a JSON string
vpsv1_cpu_usage_process_cpu_usage_process_resource_instance = VPSV1CpuUsageProcessCpuUsageProcessResource.from_json(json)
# print the JSON string representation of the object
print(VPSV1CpuUsageProcessCpuUsageProcessResource.to_json())

# convert the object into a dict
vpsv1_cpu_usage_process_cpu_usage_process_resource_dict = vpsv1_cpu_usage_process_cpu_usage_process_resource_instance.to_dict()
# create an instance of VPSV1CpuUsageProcessCpuUsageProcessResource from a dict
vpsv1_cpu_usage_process_cpu_usage_process_resource_from_dict = VPSV1CpuUsageProcessCpuUsageProcessResource.from_dict(vpsv1_cpu_usage_process_cpu_usage_process_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


