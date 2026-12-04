# VPSV2MetricsUsageMetricsResourcePointsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **int** |  | [optional] 
**cpu_usage** | [**VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsage**](VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsage.md) |  | [optional] 
**cpu_usage_throttled** | [**VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsageThrottled**](VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsageThrottled.md) |  | [optional] 
**memory** | [**VPSV2MetricsUsageMetricsResourcePointsInnerMemory**](VPSV2MetricsUsageMetricsResourcePointsInnerMemory.md) |  | [optional] 
**disk** | [**VPSV2MetricsUsageMetricsResourcePointsInnerDisk**](VPSV2MetricsUsageMetricsResourcePointsInnerDisk.md) |  | [optional] 
**bandwidth** | [**VPSV2MetricsUsageMetricsResourcePointsInnerBandwidth**](VPSV2MetricsUsageMetricsResourcePointsInnerBandwidth.md) |  | [optional] 
**uptime** | **int** | Uptime in seconds | [optional] 
**cpu_limit** | **int** | CPU limit in percentage, 0 - 100% | [optional] 

## Example

```python
from hostinger_api.models.vpsv2_metrics_usage_metrics_resource_points_inner import VPSV2MetricsUsageMetricsResourcePointsInner

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInner from a JSON string
vpsv2_metrics_usage_metrics_resource_points_inner_instance = VPSV2MetricsUsageMetricsResourcePointsInner.from_json(json)
# print the JSON string representation of the object
print(VPSV2MetricsUsageMetricsResourcePointsInner.to_json())

# convert the object into a dict
vpsv2_metrics_usage_metrics_resource_points_inner_dict = vpsv2_metrics_usage_metrics_resource_points_inner_instance.to_dict()
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInner from a dict
vpsv2_metrics_usage_metrics_resource_points_inner_from_dict = VPSV2MetricsUsageMetricsResourcePointsInner.from_dict(vpsv2_metrics_usage_metrics_resource_points_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


