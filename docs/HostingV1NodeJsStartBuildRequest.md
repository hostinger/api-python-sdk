# HostingV1NodeJsStartBuildRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node_version** | **int** | Node.js version | 
**app_type** | **str** | Node.js application type | 
**root_directory** | **str** | Application root directory (where package.json is located) relative to public_html | 
**output_directory** | **str** | Build output directory relative to the root directory | 
**build_script** | **str** | Build script that will be ran to build the application | 
**entry_file** | **str** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. | [optional] 
**package_manager** | **str** | Package manager | [optional] 
**runtime** | **str** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the runtime stored in the build settings (node when none are stored). Use bun for a TypeScript entry file. | [optional] 
**source_type** | **str** | Where the files come from: &#x60;archive&#x60; (an uploaded archive on the website) or &#x60;git&#x60; (a branch of a repository reachable through a Git installation). | 
**source_options** | [**HostingV1NodeJsStartBuildRequestSourceOptions**](HostingV1NodeJsStartBuildRequestSourceOptions.md) |  | 

## Example

```python
from hostinger_api.models.hosting_v1_node_js_start_build_request import HostingV1NodeJsStartBuildRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1NodeJsStartBuildRequest from a JSON string
hosting_v1_node_js_start_build_request_instance = HostingV1NodeJsStartBuildRequest.from_json(json)
# print the JSON string representation of the object
print(HostingV1NodeJsStartBuildRequest.to_json())

# convert the object into a dict
hosting_v1_node_js_start_build_request_dict = hosting_v1_node_js_start_build_request_instance.to_dict()
# create an instance of HostingV1NodeJsStartBuildRequest from a dict
hosting_v1_node_js_start_build_request_from_dict = HostingV1NodeJsStartBuildRequest.from_dict(hosting_v1_node_js_start_build_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


