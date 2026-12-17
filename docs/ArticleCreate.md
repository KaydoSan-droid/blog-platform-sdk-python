# ArticleCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**content** | **str** |  | 
**author** | **str** |  | 
**tags** | **List[str]** |  | [optional] 

## Example

```python
from blog_platform_sdk.models.article_create import ArticleCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCreate from a JSON string
article_create_instance = ArticleCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleCreate.to_json())

# convert the object into a dict
article_create_dict = article_create_instance.to_dict()
# create an instance of ArticleCreate from a dict
article_create_from_dict = ArticleCreate.from_dict(article_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


