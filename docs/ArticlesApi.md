# blog_platform_sdk.ArticlesApi

All URIs are relative to *https://api.blogplatform.example/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archive_article**](ArticlesApi.md#archive_article) | **POST** /articles/{articleId}/archive | Archive an article
[**create_article**](ArticlesApi.md#create_article) | **POST** /articles | Create an article
[**delete_article**](ArticlesApi.md#delete_article) | **DELETE** /articles/{articleId} | Delete an article
[**get_article**](ArticlesApi.md#get_article) | **GET** /articles/{articleId} | Get an article
[**list_articles**](ArticlesApi.md#list_articles) | **GET** /articles | List articles
[**publish_article**](ArticlesApi.md#publish_article) | **POST** /articles/{articleId}/publish | Publish an article
[**update_article**](ArticlesApi.md#update_article) | **PATCH** /articles/{articleId} | Update an article


# **archive_article**
> Article archive_article(article_id)

Archive an article

Moves an article to the archive. An archived article cannot be edited or published.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article import Article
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_id = 1 # int | Article identifier.

    try:
        # Archive an article
        api_response = api_instance.archive_article(article_id)
        print("The response of ArticlesApi->archive_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->archive_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 

### Return type

[**Article**](Article.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The archived article. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |
**409** | The operation is not possible in the current state of the resource. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_article**
> Article create_article(article_create)

Create an article

Creates a new article with the `draft` status.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article import Article
from blog_platform_sdk.models.article_create import ArticleCreate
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_create = blog_platform_sdk.ArticleCreate() # ArticleCreate | 

    try:
        # Create an article
        api_response = api_instance.create_article(article_create)
        print("The response of ArticlesApi->create_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->create_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_create** | [**ArticleCreate**](ArticleCreate.md)|  | 

### Return type

[**Article**](Article.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The article was created. |  * Location - URL of the created article. <br>  |
**400** | The request is malformed or the data failed validation. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_article**
> delete_article(article_id)

Delete an article

Deletes an article together with all of its comments.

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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_id = 1 # int | Article identifier.

    try:
        # Delete an article
        api_instance.delete_article(article_id)
    except Exception as e:
        print("Exception when calling ArticlesApi->delete_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 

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
**204** | The article and its comments were deleted. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_article**
> Article get_article(article_id)

Get an article

Returns an article by its identifier. Every successful request for a
`published` article increases its `views` counter. Articles that are
not published are visible only to their author.


### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article import Article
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_id = 1 # int | Article identifier.

    try:
        # Get an article
        api_response = api_instance.get_article(article_id)
        print("The response of ArticlesApi->get_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->get_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 

### Return type

[**Article**](Article.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The article. |  -  |
**404** | The requested resource does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_articles**
> ArticleList list_articles(status=status, q=q, author=author, sort=sort, order=order, page=page, per_page=per_page)

List articles

Returns a page of articles, newest first by default. Anonymous clients
always receive only `published` articles. An authenticated author can
also request `draft` and `archived` articles by `status`.


### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article_list import ArticleList
from blog_platform_sdk.models.article_status import ArticleStatus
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    status = blog_platform_sdk.ArticleStatus() # ArticleStatus | Return only articles with this status. (optional)
    q = 'python' # str | Case-insensitive search in the title or an exact tag. (optional)
    author = 'author_example' # str | Return only articles of this author. (optional)
    sort = 'createdAt' # str | Sort field. (optional) (default to 'createdAt')
    order = 'desc' # str | Sort direction. (optional) (default to 'desc')
    page = 1 # int | Page number, starting from 1. (optional) (default to 1)
    per_page = 20 # int | Number of items per page. (optional) (default to 20)

    try:
        # List articles
        api_response = api_instance.list_articles(status=status, q=q, author=author, sort=sort, order=order, page=page, per_page=per_page)
        print("The response of ArticlesApi->list_articles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->list_articles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | [**ArticleStatus**](.md)| Return only articles with this status. | [optional] 
 **q** | **str**| Case-insensitive search in the title or an exact tag. | [optional] 
 **author** | **str**| Return only articles of this author. | [optional] 
 **sort** | **str**| Sort field. | [optional] [default to &#39;createdAt&#39;]
 **order** | **str**| Sort direction. | [optional] [default to &#39;desc&#39;]
 **page** | **int**| Page number, starting from 1. | [optional] [default to 1]
 **per_page** | **int**| Number of items per page. | [optional] [default to 20]

### Return type

[**ArticleList**](ArticleList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of articles. |  -  |
**400** | The request is malformed or the data failed validation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **publish_article**
> Article publish_article(article_id)

Publish an article

Moves an article from `draft` to `published`.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article import Article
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_id = 1 # int | Article identifier.

    try:
        # Publish an article
        api_response = api_instance.publish_article(article_id)
        print("The response of ArticlesApi->publish_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->publish_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 

### Return type

[**Article**](Article.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The published article. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |
**409** | The operation is not possible in the current state of the resource. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_article**
> Article update_article(article_id, article_update)

Update an article

Partially updates the title and/or the content of an article. Only the
provided properties are changed. An archived article cannot be edited.


### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import blog_platform_sdk
from blog_platform_sdk.models.article import Article
from blog_platform_sdk.models.article_update import ArticleUpdate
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
    api_instance = blog_platform_sdk.ArticlesApi(api_client)
    article_id = 1 # int | Article identifier.
    article_update = blog_platform_sdk.ArticleUpdate() # ArticleUpdate | 

    try:
        # Update an article
        api_response = api_instance.update_article(article_id, article_update)
        print("The response of ArticlesApi->update_article:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ArticlesApi->update_article: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_id** | **int**| Article identifier. | 
 **article_update** | [**ArticleUpdate**](ArticleUpdate.md)|  | 

### Return type

[**Article**](Article.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated article. |  -  |
**400** | The request is malformed or the data failed validation. |  -  |
**401** | The access token is missing, invalid or expired. |  -  |
**403** | The token is valid, but the user is not allowed to perform the action. |  -  |
**404** | The requested resource does not exist. |  -  |
**409** | The operation is not possible in the current state of the resource. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

