# HostingV1GitGitAutoDeploymentResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Auto-deployment UUID, used to read its logs | 
**state** | **str** | &#x60;deploying&#x60; while the deployment runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | 
**details** | [**HostingV1GitGitAutoDeploymentDetailsResource**](HostingV1GitGitAutoDeploymentDetailsResource.md) |  | 
**error_message** | **str** | Why the deployment failed; null unless &#x60;state&#x60; is &#x60;failed&#x60; | 
**created_at** | **datetime** | When the deployment started | 
**updated_at** | **datetime** | When the deployment state last changed | 

## Example

```python
from hostinger_api.models.hosting_v1_git_git_auto_deployment_resource import HostingV1GitGitAutoDeploymentResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1GitGitAutoDeploymentResource from a JSON string
hosting_v1_git_git_auto_deployment_resource_instance = HostingV1GitGitAutoDeploymentResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1GitGitAutoDeploymentResource.to_json())

# convert the object into a dict
hosting_v1_git_git_auto_deployment_resource_dict = hosting_v1_git_git_auto_deployment_resource_instance.to_dict()
# create an instance of HostingV1GitGitAutoDeploymentResource from a dict
hosting_v1_git_git_auto_deployment_resource_from_dict = HostingV1GitGitAutoDeploymentResource.from_dict(hosting_v1_git_git_auto_deployment_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


