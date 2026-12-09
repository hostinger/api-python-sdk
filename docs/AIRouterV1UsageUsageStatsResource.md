# AIRouterV1UsageUsageStatsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **datetime** | Start of the period | [optional] 
**until** | **datetime** | End of the period, when the stats were generated | [optional] 
**totals** | [**AIRouterV1UsageUsageMetricsResource**](AIRouterV1UsageUsageMetricsResource.md) |  | [optional] 
**stats** | [**List[AIRouterV1UsageUsageStatsBucketResource]**](AIRouterV1UsageUsageStatsBucketResource.md) | Buckets sized by &#x60;period&#x60;, oldest first. Buckets without traffic are omitted | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_usage_usage_stats_resource import AIRouterV1UsageUsageStatsResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1UsageUsageStatsResource from a JSON string
ai_router_v1_usage_usage_stats_resource_instance = AIRouterV1UsageUsageStatsResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1UsageUsageStatsResource.to_json())

# convert the object into a dict
ai_router_v1_usage_usage_stats_resource_dict = ai_router_v1_usage_usage_stats_resource_instance.to_dict()
# create an instance of AIRouterV1UsageUsageStatsResource from a dict
ai_router_v1_usage_usage_stats_resource_from_dict = AIRouterV1UsageUsageStatsResource.from_dict(ai_router_v1_usage_usage_stats_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


