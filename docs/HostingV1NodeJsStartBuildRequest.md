# HostingV1NodeJsStartBuildRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node_version** | **int** | Node.js version | 
**app_type** | **str** | Node.js application type. Leave it out or send null for a static site: dependencies are installed, the build script runs if one is sent and the output directory is published as static files. A server application needs its type, otherwise it is not set up to run and is not restarted after the deployment; use &#x60;other&#x60; with &#x60;entry_file&#x60; when its framework is not listed. | [optional] 
**root_directory** | **str** | Application root directory (where package.json is located), relative to the top level of the archive or repository. Leave it out or send null when package.json is at the top level. | [optional] 
**output_directory** | **str** | Build output directory relative to the root directory. When it is left out and &#x60;build_script&#x60; is sent, the framework&#39;s usual directory is used: &#x60;.next&#x60; for Next.js, &#x60;.output&#x60; for Nuxt and Nitro, &#x60;dist&#x60; for NestJS, Astro, Vite, Vue, Svelte and Parcel, &#x60;build&#x60; for SvelteKit, React Router, React and Create React App, &#x60;public&#x60; for Gatsby. With an &#x60;entry_file&#x60;, only Next.js, Nuxt, Nitro, NestJS, Astro, SvelteKit and React Router get it, and only when &#x60;entry_file&#x60; is not already inside it. Send it for Angular and whenever the build writes somewhere else: otherwise the root directory itself is published, so a static site serves its source files and a server application can fail or stop responding. Leave it out or send null when there is no build step: a build with no &#x60;build_script&#x60; fails if it is sent. | [optional] 
**build_script** | **str** | Name of the package.json script that builds the application. Leave it out or send null when the application has no build step: dependencies are installed and no script is run. | [optional] 
**entry_file** | **str** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can&#39;t reliably run TypeScript. | [optional] 
**package_manager** | **str** | Package manager | [optional] 
**runtime** | **str** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the runtime stored in the build settings (node when none are stored). Use bun for a TypeScript entry file. | [optional] 
**overwrite** | **bool** | Whether the files already on the website may be deleted; this cannot be undone. The first Node.js build of a website replaces everything in its document root. When false (default), a &#x60;git&#x60; build on a website that has files and no completed Node.js build yet is rejected with 422; a website with only &#x60;default.php&#x60; or hidden files counts as empty. Send true only after the user agreed to replace those files. Not needed for &#x60;archive&#x60; builds. | [optional] [default to False]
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


