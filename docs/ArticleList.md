# ArticleList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[Article]**](Article.md) |  | 
**total** | **int** | Total number of articles that match the request. | 
**page** | **int** |  | 
**per_page** | **int** |  | 

## Example

```python
from blog_platform_sdk.models.article_list import ArticleList

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleList from a JSON string
article_list_instance = ArticleList.from_json(json)
# print the JSON string representation of the object
print(ArticleList.to_json())

# convert the object into a dict
article_list_dict = article_list_instance.to_dict()
# create an instance of ArticleList from a dict
article_list_from_dict = ArticleList.from_dict(article_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


