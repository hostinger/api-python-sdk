# AIRouterV1UsageUsageStatsBucketResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | Bucket start in UTC, formatted &#x60;Y-m-d H:i:s&#x60;. Daily buckets start at 00:00:00 | [optional] 
**requests** | **int** |  | [optional] 
**errors** | **int** |  | [optional] 
**input_tokens** | **int** |  | [optional] 
**output_tokens** | **int** |  | [optional] 
**cache_read_tokens** | **int** |  | [optional] 
**cache_write_tokens** | **int** |  | [optional] 
**charged_cost** | **str** | Credits charged (1 credit &#x3D; $0.01), 8 decimal places | [optional] 
**cache_optimization** | **str** | Credits saved by prompt caching (1 credit &#x3D; $0.01), 8 decimal places, informational only | [optional] 
**avg_latency_ms** | **int** | Mean request latency in milliseconds, &#x60;0&#x60; when there were no requests | [optional] 
**models** | [**List[AIRouterV1UsageUsageStatsModelResource]**](AIRouterV1UsageUsageStatsModelResource.md) | Usage in this bucket per model, ordered by model code | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_usage_usage_stats_bucket_resource import AIRouterV1UsageUsageStatsBucketResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1UsageUsageStatsBucketResource from a JSON string
ai_router_v1_usage_usage_stats_bucket_resource_instance = AIRouterV1UsageUsageStatsBucketResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1UsageUsageStatsBucketResource.to_json())

# convert the object into a dict
ai_router_v1_usage_usage_stats_bucket_resource_dict = ai_router_v1_usage_usage_stats_bucket_resource_instance.to_dict()
# create an instance of AIRouterV1UsageUsageStatsBucketResource from a dict
ai_router_v1_usage_usage_stats_bucket_resource_from_dict = AIRouterV1UsageUsageStatsBucketResource.from_dict(ai_router_v1_usage_usage_stats_bucket_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


