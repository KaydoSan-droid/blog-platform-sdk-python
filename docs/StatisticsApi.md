# blog_platform_sdk.StatisticsApi

All URIs are relative to *https://api.blogplatform.example/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_statistics**](StatisticsApi.md#get_statistics) | **GET** /statistics | Get platform statistics


# **get_statistics**
> Statistics get_statistics()

Get platform statistics

Returns aggregated numbers about articles, comments and views.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.statistics import Statistics
from blog_platform_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.blogplatform.example/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = blog_platform_sdk.Configuration(
    host = "https://api.blogplatform.example/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = blog_platform_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with blog_platform_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = blog_platform_sdk.StatisticsApi(api_client)

    try:
        # Get platform statistics
        api_response = api_instance.get_statistics()
        print("The response of StatisticsApi->get_statistics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StatisticsApi->get_statistics: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Statistics**](Statistics.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Platform statistics. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

