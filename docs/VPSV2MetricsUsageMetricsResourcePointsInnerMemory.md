# VPSV2MetricsUsageMetricsResourcePointsInnerMemory

Memory usage in bytes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used_avg** | **int** |  | [optional] 
**used_max** | **int** |  | [optional] 
**total** | **int** |  | [optional] 

## Example

```python
from hostinger_api.models.vpsv2_metrics_usage_metrics_resource_points_inner_memory import VPSV2MetricsUsageMetricsResourcePointsInnerMemory

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInnerMemory from a JSON string
vpsv2_metrics_usage_metrics_resource_points_inner_memory_instance = VPSV2MetricsUsageMetricsResourcePointsInnerMemory.from_json(json)
# print the JSON string representation of the object
print(VPSV2MetricsUsageMetricsResourcePointsInnerMemory.to_json())

# convert the object into a dict
vpsv2_metrics_usage_metrics_resource_points_inner_memory_dict = vpsv2_metrics_usage_metrics_resource_points_inner_memory_instance.to_dict()
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInnerMemory from a dict
vpsv2_metrics_usage_metrics_resource_points_inner_memory_from_dict = VPSV2MetricsUsageMetricsResourcePointsInnerMemory.from_dict(vpsv2_metrics_usage_metrics_resource_points_inner_memory_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


