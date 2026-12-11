# DNSV1ZoneRecordUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the record: &#x60;@&#x60; for the domain itself, or a subdomain such as &#x60;www&#x60; | 
**type** | **str** | Type of the record | 
**content** | **str** | Current value of the one record to change, as returned by the zone records list | 
**new_content** | **str** | Value that replaces &#x60;content&#x60; | 
**ttl** | **int** | TTL (Time-To-Live) in seconds for every value of this name and type. Kept when omitted | [optional] 

## Example

```python
from hostinger_api.models.dnsv1_zone_record_update_request import DNSV1ZoneRecordUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DNSV1ZoneRecordUpdateRequest from a JSON string
dnsv1_zone_record_update_request_instance = DNSV1ZoneRecordUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(DNSV1ZoneRecordUpdateRequest.to_json())

# convert the object into a dict
dnsv1_zone_record_update_request_dict = dnsv1_zone_record_update_request_instance.to_dict()
# create an instance of DNSV1ZoneRecordUpdateRequest from a dict
dnsv1_zone_record_update_request_from_dict = DNSV1ZoneRecordUpdateRequest.from_dict(dnsv1_zone_record_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


