# ReachV1AutomationsStepsStoreRequest

Add a step to an automation workflow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Role of the step. A workflow has one &#x60;trigger&#x60; as its entry point, followed by &#x60;action&#x60; steps that send email or wait and &#x60;conditional&#x60; steps that branch. &#x60;type&#x60; and &#x60;value&#x60; must belong together: &#x60;trigger&#x60; takes &#x60;new_contact&#x60;, &#x60;new_segment_contact&#x60;, &#x60;contact_entered_segment&#x60;, &#x60;form_submitted&#x60;, &#x60;webhook&#x60; or &#x60;send_campaign&#x60;, &#x60;action&#x60; takes &#x60;send_welcome_email&#x60;, &#x60;send_email&#x60; or &#x60;delay&#x60;, and &#x60;conditional&#x60; takes &#x60;decision&#x60;. | 
**value** | **str** | The concrete trigger, action, decision or delay this step performs. | 
**parent_uuid** | **str** | The step this one follows. Required for every step except the trigger; a trigger is the first step and takes no parent. For a step after a &#x60;decision&#x60; step, send the decision step&#39;s UUID together with &#x60;branch&#x60;. | [optional] 
**branch** | **str** | Required when &#x60;parent_uuid&#x60; is a &#x60;decision&#x60; step: &#x60;yes&#x60; for contacts that meet its conditions, &#x60;no&#x60; for the rest. | [optional] 
**step_config** | **object** | Step configuration, returned as &#x60;config&#x60; when you list the steps; the shape depends on &#x60;value&#x60;: - &#x60;send_email&#x60;: &#x60;params&#x60; with &#x60;sender_email&#x60;, &#x60;sender_name&#x60;, &#x60;subject&#x60;, &#x60;template_uuid&#x60; and   optionally &#x60;preheader&#x60;. The step&#39;s own email is created for you, so never send &#x60;campaign_uuid&#x60;. - &#x60;delay&#x60;: &#x60;{\&quot;unit\&quot;: \&quot;days\&quot;, \&quot;value\&quot;: 2}&#x60;; &#x60;unit&#x60; is &#x60;minutes&#x60;, &#x60;hours&#x60;, &#x60;days&#x60;, &#x60;weeks&#x60; or   &#x60;timestamp&#x60;, which takes an ISO date as &#x60;value&#x60;. - &#x60;decision&#x60;: &#x60;condition_type&#x60; (&#x60;email_engagement&#x60; or &#x60;segment_membership&#x60;), &#x60;logic&#x60; (&#x60;and&#x60;: all   conditions must hold, &#x60;or&#x60;: at least one) and &#x60;conditions&#x60;, each with the same &#x60;type&#x60; as   &#x60;condition_type&#x60;; a &#x60;segment_membership&#x60; condition is &#x60;{\&quot;type\&quot;: \&quot;segment_membership\&quot;, \&quot;match\&quot;:   \&quot;equals\&quot;, \&quot;segment_uuid\&quot;: \&quot;...\&quot;}&#x60;, up to 10 distinct segments. - &#x60;new_segment_contact&#x60; and &#x60;contact_entered_segment&#x60;: &#x60;{\&quot;segment_uuids\&quot;: [\&quot;...\&quot;]}&#x60;. - &#x60;form_submitted&#x60;: &#x60;form_uuid&#x60; and optionally &#x60;new_contacts_only&#x60;. - &#x60;webhook&#x60;: &#x60;{\&quot;webhooks\&quot;: [\&quot;cart.abandoned\&quot;]}&#x60;. - &#x60;new_contact&#x60; needs none. List the steps of an existing automation to see complete configurations. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_automations_steps_store_request import ReachV1AutomationsStepsStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1AutomationsStepsStoreRequest from a JSON string
reach_v1_automations_steps_store_request_instance = ReachV1AutomationsStepsStoreRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1AutomationsStepsStoreRequest.to_json())

# convert the object into a dict
reach_v1_automations_steps_store_request_dict = reach_v1_automations_steps_store_request_instance.to_dict()
# create an instance of ReachV1AutomationsStepsStoreRequest from a dict
reach_v1_automations_steps_store_request_from_dict = ReachV1AutomationsStepsStoreRequest.from_dict(reach_v1_automations_steps_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


