# ManagedAppsV1MetricsMetricsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **str** |  | [optional] 
**resolution** | **str** | Interval each point covers | [optional] 
**points** | [**List[ManagedAppsV1MetricsMetricsPointResource]**](ManagedAppsV1MetricsMetricsPointResource.md) | Array of [&#x60;ManagedApps.V1.Metrics.MetricsPointResource&#x60;](#model/managedappsv1metricsmetricspointresource) | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_metrics_metrics_resource import ManagedAppsV1MetricsMetricsResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1MetricsMetricsResource from a JSON string
managed_apps_v1_metrics_metrics_resource_instance = ManagedAppsV1MetricsMetricsResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1MetricsMetricsResource.to_json())

# convert the object into a dict
managed_apps_v1_metrics_metrics_resource_dict = managed_apps_v1_metrics_metrics_resource_instance.to_dict()
# create an instance of ManagedAppsV1MetricsMetricsResource from a dict
managed_apps_v1_metrics_metrics_resource_from_dict = ManagedAppsV1MetricsMetricsResource.from_dict(managed_apps_v1_metrics_metrics_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


