# VPSV2MetricsUsageMetricsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **str** | Trailing time range | [optional] 
**resolution** | **str** | Time between data points | [optional] 
**points** | [**List[VPSV2MetricsUsageMetricsResourcePointsInner]**](VPSV2MetricsUsageMetricsResourcePointsInner.md) | Time-series data points | [optional] 

## Example

```python
from hostinger_api.models.vpsv2_metrics_usage_metrics_resource import VPSV2MetricsUsageMetricsResource

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV2MetricsUsageMetricsResource from a JSON string
vpsv2_metrics_usage_metrics_resource_instance = VPSV2MetricsUsageMetricsResource.from_json(json)
# print the JSON string representation of the object
print(VPSV2MetricsUsageMetricsResource.to_json())

# convert the object into a dict
vpsv2_metrics_usage_metrics_resource_dict = vpsv2_metrics_usage_metrics_resource_instance.to_dict()
# create an instance of VPSV2MetricsUsageMetricsResource from a dict
vpsv2_metrics_usage_metrics_resource_from_dict = VPSV2MetricsUsageMetricsResource.from_dict(vpsv2_metrics_usage_metrics_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


