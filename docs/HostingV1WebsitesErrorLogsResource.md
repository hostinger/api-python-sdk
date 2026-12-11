# HostingV1WebsitesErrorLogsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**logs** | **List[str]** | Lines of the website error log as the web server wrote them, most recent last. Empty when nothing is logged. | 

## Example

```python
from hostinger_api.models.hosting_v1_websites_error_logs_resource import HostingV1WebsitesErrorLogsResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1WebsitesErrorLogsResource from a JSON string
hosting_v1_websites_error_logs_resource_instance = HostingV1WebsitesErrorLogsResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1WebsitesErrorLogsResource.to_json())

# convert the object into a dict
hosting_v1_websites_error_logs_resource_dict = hosting_v1_websites_error_logs_resource_instance.to_dict()
# create an instance of HostingV1WebsitesErrorLogsResource from a dict
hosting_v1_websites_error_logs_resource_from_dict = HostingV1WebsitesErrorLogsResource.from_dict(hosting_v1_websites_error_logs_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


