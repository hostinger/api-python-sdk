# VPSV2MetricsUsageMetricsResourcePointsInnerDisk

Disk usage in bytes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used_avg** | **int** |  | [optional] 
**used_max** | **int** |  | [optional] 

## Example

```python
from hostinger_api.models.vpsv2_metrics_usage_metrics_resource_points_inner_disk import VPSV2MetricsUsageMetricsResourcePointsInnerDisk

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInnerDisk from a JSON string
vpsv2_metrics_usage_metrics_resource_points_inner_disk_instance = VPSV2MetricsUsageMetricsResourcePointsInnerDisk.from_json(json)
# print the JSON string representation of the object
print(VPSV2MetricsUsageMetricsResourcePointsInnerDisk.to_json())

# convert the object into a dict
vpsv2_metrics_usage_metrics_resource_points_inner_disk_dict = vpsv2_metrics_usage_metrics_resource_points_inner_disk_instance.to_dict()
# create an instance of VPSV2MetricsUsageMetricsResourcePointsInnerDisk from a dict
vpsv2_metrics_usage_metrics_resource_points_inner_disk_from_dict = VPSV2MetricsUsageMetricsResourcePointsInnerDisk.from_dict(vpsv2_metrics_usage_metrics_resource_points_inner_disk_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


