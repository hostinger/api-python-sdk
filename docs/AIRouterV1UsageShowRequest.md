# AIRouterV1UsageShowRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **str** |  | [optional] [default to '24h']

## Example

```python
from hostinger_api.models.ai_router_v1_usage_show_request import AIRouterV1UsageShowRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1UsageShowRequest from a JSON string
ai_router_v1_usage_show_request_instance = AIRouterV1UsageShowRequest.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1UsageShowRequest.to_json())

# convert the object into a dict
ai_router_v1_usage_show_request_dict = ai_router_v1_usage_show_request_instance.to_dict()
# create an instance of AIRouterV1UsageShowRequest from a dict
ai_router_v1_usage_show_request_from_dict = AIRouterV1UsageShowRequest.from_dict(ai_router_v1_usage_show_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


