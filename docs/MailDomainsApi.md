# hostinger_api.MailDomainsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**verify_mail_domain_ownership_v1**](MailDomainsApi.md#verify_mail_domain_ownership_v1) | **POST** /api/mail/v1/domains/verify-ownership | Verify mail domain ownership


# **verify_mail_domain_ownership_v1**
> MailV1DomainsDomainOwnershipResource verify_mail_domain_ownership_v1(mail_v1_schema_verify_domain_ownership_request_schema)

Verify mail domain ownership

Check whether you own a domain before attaching it to a mail order, and get the
DNS records that prove ownership when you do not own it yet.

A domain registered in your Hostinger account, or one whose ownership was proven
before, returns `is_verified: true` and needs nothing else. For any other domain
the response has `is_verified: false` together with a TXT record and a list of
nameservers: add the TXT record to the domain's DNS zone, or point the domain to
the nameservers, then call this endpoint again. Each call re-checks the domain.
DNS changes take time to propagate, so wait about a minute between calls.

Once the domain is verified, attach it to the order with the set up order domain
endpoint (`POST /api/mail/v1/orders/{orderId}/setup`).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.mail_v1_domains_domain_ownership_resource import MailV1DomainsDomainOwnershipResource
from hostinger_api.models.mail_v1_schema_verify_domain_ownership_request_schema import MailV1SchemaVerifyDomainOwnershipRequestSchema
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.MailDomainsApi(api_client)
    mail_v1_schema_verify_domain_ownership_request_schema = hostinger_api.MailV1SchemaVerifyDomainOwnershipRequestSchema() # MailV1SchemaVerifyDomainOwnershipRequestSchema | 

    try:
        # Verify mail domain ownership
        api_response = api_instance.verify_mail_domain_ownership_v1(mail_v1_schema_verify_domain_ownership_request_schema)
        print("The response of MailDomainsApi->verify_mail_domain_ownership_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MailDomainsApi->verify_mail_domain_ownership_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mail_v1_schema_verify_domain_ownership_request_schema** | [**MailV1SchemaVerifyDomainOwnershipRequestSchema**](MailV1SchemaVerifyDomainOwnershipRequestSchema.md)|  | 

### Return type

[**MailV1DomainsDomainOwnershipResource**](MailV1DomainsDomainOwnershipResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**422** | Error response |  -  |
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

