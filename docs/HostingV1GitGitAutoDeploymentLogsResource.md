# HostingV1GitGitAutoDeploymentLogsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**logs** | **str** | Deployment log so far; null when no log is available | 
**lines** | **int** | Number of lines in &#x60;logs&#x60; | 

## Example

```python
from hostinger_api.models.hosting_v1_git_git_auto_deployment_logs_resource import HostingV1GitGitAutoDeploymentLogsResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1GitGitAutoDeploymentLogsResource from a JSON string
hosting_v1_git_git_auto_deployment_logs_resource_instance = HostingV1GitGitAutoDeploymentLogsResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1GitGitAutoDeploymentLogsResource.to_json())

# convert the object into a dict
hosting_v1_git_git_auto_deployment_logs_resource_dict = hosting_v1_git_git_auto_deployment_logs_resource_instance.to_dict()
# create an instance of HostingV1GitGitAutoDeploymentLogsResource from a dict
hosting_v1_git_git_auto_deployment_logs_resource_from_dict = HostingV1GitGitAutoDeploymentLogsResource.from_dict(hosting_v1_git_git_auto_deployment_logs_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


