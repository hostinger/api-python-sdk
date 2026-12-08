# ManagedAppsV1MetricsMetricsPointResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **int** | Start of the interval, Unix timestamp | [optional] 
**cpu_usage_avg** | **float** | Average CPU usage over the interval, in percent | [optional] 
**cpu_usage_max** | **float** | Peak CPU usage over the interval, in percent | [optional] 
**memory_used_avg** | **int** | Average used memory over the interval, in bytes | [optional] 
**memory_used_max** | **int** | Peak used memory over the interval, in bytes | [optional] 
**memory_total** | **int** | Total memory of the virtual machine, in bytes | [optional] 
**disk_used_avg** | **int** | Average used disk space over the interval, in bytes | [optional] 
**disk_used_max** | **int** | Peak used disk space over the interval, in bytes | [optional] 
**bandwidth_in** | **int** | Bytes received over the interval | [optional] 
**bandwidth_out** | **int** | Bytes sent over the interval | [optional] 
**bandwidth_month_total** | **int** | Bytes received and sent since the first of the month (UTC) up to this point | [optional] 
**cpu_limit** | **int** | CPU limit in percent, &#x60;null&#x60; without a limit | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_metrics_metrics_point_resource import ManagedAppsV1MetricsMetricsPointResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1MetricsMetricsPointResource from a JSON string
managed_apps_v1_metrics_metrics_point_resource_instance = ManagedAppsV1MetricsMetricsPointResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1MetricsMetricsPointResource.to_json())

# convert the object into a dict
managed_apps_v1_metrics_metrics_point_resource_dict = managed_apps_v1_metrics_metrics_point_resource_instance.to_dict()
# create an instance of ManagedAppsV1MetricsMetricsPointResource from a dict
managed_apps_v1_metrics_metrics_point_resource_from_dict = ManagedAppsV1MetricsMetricsPointResource.from_dict(managed_apps_v1_metrics_metrics_point_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


