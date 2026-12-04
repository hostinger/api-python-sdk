# VPSV2VirtualMachineMetricGetRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **str** | Trailing time range: daily (5m resolution), weekly/monthly (1h), 6months (1d) | 

## Example

```python
from hostinger_api.models.vpsv2_virtual_machine_metric_get_request import VPSV2VirtualMachineMetricGetRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV2VirtualMachineMetricGetRequest from a JSON string
vpsv2_virtual_machine_metric_get_request_instance = VPSV2VirtualMachineMetricGetRequest.from_json(json)
# print the JSON string representation of the object
print(VPSV2VirtualMachineMetricGetRequest.to_json())

# convert the object into a dict
vpsv2_virtual_machine_metric_get_request_dict = vpsv2_virtual_machine_metric_get_request_instance.to_dict()
# create an instance of VPSV2VirtualMachineMetricGetRequest from a dict
vpsv2_virtual_machine_metric_get_request_from_dict = VPSV2VirtualMachineMetricGetRequest.from_dict(vpsv2_virtual_machine_metric_get_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


