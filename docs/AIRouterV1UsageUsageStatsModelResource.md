# AIRouterV1UsageUsageStatsModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** | Model code | [optional] 
**name** | **str** | Model name from the catalog, &#x60;null&#x60; when the model is no longer in it | [optional] 
**requests** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 
**input_tokens** | **int** |  | [optional] 
**output_tokens** | **int** |  | [optional] 
**cache_read_tokens** | **int** |  | [optional] 
**cache_write_tokens** | **int** |  | [optional] 
**charged_cost** | **str** | Credits charged (1 credit &#x3D; $0.01), 8 decimal places | [optional] 
**cache_optimization** | **str** | Credits saved by prompt caching (1 credit &#x3D; $0.01), 8 decimal places, informational only | [optional] 
**avg_latency_ms** | **int** | Mean request latency in milliseconds, &#x60;0&#x60; when there were no requests | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_usage_usage_stats_model_resource import AIRouterV1UsageUsageStatsModelResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1UsageUsageStatsModelResource from a JSON string
ai_router_v1_usage_usage_stats_model_resource_instance = AIRouterV1UsageUsageStatsModelResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1UsageUsageStatsModelResource.to_json())

# convert the object into a dict
ai_router_v1_usage_usage_stats_model_resource_dict = ai_router_v1_usage_usage_stats_model_resource_instance.to_dict()
# create an instance of AIRouterV1UsageUsageStatsModelResource from a dict
ai_router_v1_usage_usage_stats_model_resource_from_dict = AIRouterV1UsageUsageStatsModelResource.from_dict(ai_router_v1_usage_usage_stats_model_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


