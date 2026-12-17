# blog_platform_sdk.CommentsApi

All URIs are relative to *https://api.blogplatform.example/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_comment**](CommentsApi.md#create_comment) | **POST** /articles/{articleId}/comments | Add a comment
[**delete_comment**](CommentsApi.md#delete_comment) | **DELETE** /comments/{commentId} | Delete a comment
[**get_comment**](CommentsApi.md#get_comment) | **GET** /comments/{commentId} | Get a comment
[**like_comment**](CommentsApi.md#like_comment) | **POST** /comments/{commentId}/likes | Like a comment
[**list_comments**](CommentsApi.md#list_comments) | **GET** /articles/{articleId}/comments | List comments of an article
[**update_comment**](CommentsApi.md#update_comment) | **PATCH** /comments/{commentId} | Edit a comment


# **create_comment**
> Comment create_comment(article_id, comment_create)

Add a comment

Adds a comment to a **published** article.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.comment import Comment
from blog_platform_sdk.models.comment_create import CommentCreate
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    article_id = 1 # int | Article identifier.
    comment_create = blog_platform_sdk.CommentCreate() # CommentCreate | 

    try:
        # Add a comment
        api_response = api_instance.create_comment(article_id, comment_create)
        print("The response of CommentsApi->create_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CommentsApi->create_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 
 **comment_create** | [**CommentCreate**](CommentCreate.md)|  | 

### Return type

[**Comment**](Comment.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The comment was created. |  * Location - URL of the created comment. <br>  |
**400** | The request is malformed or the data failed validation. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**404** | The requested resource does not exist. |  -  |
**409** | The operation is not possible in the current state of the resource. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_comment**
> delete_comment(comment_id)

Delete a comment

Deletes a comment. Allowed only for the author of the comment.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    comment_id = 1 # int | Comment identifier.

    try:
        # Delete a comment
        api_instance.delete_comment(comment_id)
    except Exception as e:
        print("Exception when calling CommentsApi->delete_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **comment_id** | **int**| Comment identifier. | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The comment was deleted. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_comment**
> Comment get_comment(comment_id)

Get a comment

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.comment import Comment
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    comment_id = 1 # int | Comment identifier.

    try:
        # Get a comment
        api_response = api_instance.get_comment(comment_id)
        print("The response of CommentsApi->get_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CommentsApi->get_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **comment_id** | **int**| Comment identifier. | 

### Return type

[**Comment**](Comment.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The comment. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **like_comment**
> Comment like_comment(comment_id)

Like a comment

Increases the `likes` counter of a comment by one.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.comment import Comment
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    comment_id = 1 # int | Comment identifier.

    try:
        # Like a comment
        api_response = api_instance.like_comment(comment_id)
        print("The response of CommentsApi->like_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CommentsApi->like_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **comment_id** | **int**| Comment identifier. | 

### Return type

[**Comment**](Comment.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The comment with the updated counter. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_comments**
> CommentList list_comments(article_id, page=page, per_page=per_page)

List comments of an article

Returns the comments of an article in chronological order (oldest first).

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.comment_list import CommentList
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    article_id = 1 # int | Article identifier.
    page = 1 # int | Page number, starting from 1. (optional) (default to 1)
    per_page = 20 # int | Number of items per page. (optional) (default to 20)

    try:
        # List comments of an article
        api_response = api_instance.list_comments(article_id, page=page, per_page=per_page)
        print("The response of CommentsApi->list_comments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CommentsApi->list_comments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 
 **page** | **int**| Page number, starting from 1. | [optional] [default to 1]
 **per_page** | **int**| Number of items per page. | [optional] [default to 20]

### Return type

[**CommentList**](CommentList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of comments. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_comment**
> Comment update_comment(comment_id, comment_update)

Edit a comment

Changes the text of a comment. Allowed only for the author of the comment.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.comment import Comment
from blog_platform_sdk.models.comment_update import CommentUpdate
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
    api_instance = blog_platform_sdk.CommentsApi(api_client)
    comment_id = 1 # int | Comment identifier.
    comment_update = blog_platform_sdk.CommentUpdate() # CommentUpdate | 

    try:
        # Edit a comment
        api_response = api_instance.update_comment(comment_id, comment_update)
        print("The response of CommentsApi->update_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CommentsApi->update_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **comment_id** | **int**| Comment identifier. | 
 **comment_update** | [**CommentUpdate**](CommentUpdate.md)|  | 

### Return type

[**Comment**](Comment.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated comment. |  -  |
**400** | The request is malformed or the data failed validation. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

