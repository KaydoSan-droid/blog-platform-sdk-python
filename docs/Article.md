# Article


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly] 
**title** | **str** |  | 
**content** | **str** |  | 
**author** | **str** |  | 
**tags** | **List[str]** | Search tags in lower case. | 
**status** | [**ArticleStatus**](ArticleStatus.md) |  | 
**created_at** | **datetime** |  | [readonly] 
**updated_at** | **datetime** | Time of the last change, &#x60;null&#x60; if the article was never changed. | [optional] [readonly] 
**views** | **int** |  | [readonly] 
**reading_time_minutes** | **int** | Estimated reading time (200 words per minute). | [optional] [readonly] 

## Example

```python
from blog_platform_sdk.models.article import Article

# TODO update the JSON string below
json = "{}"
# create an instance of Article from a JSON string
article_instance = Article.from_json(json)
# print the JSON string representation of the object
print(Article.to_json())

# convert the object into a dict
article_dict = article_instance.to_dict()
# create an instance of Article from a dict
article_from_dict = Article.from_dict(article_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


