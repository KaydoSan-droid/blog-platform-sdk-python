# ArticleUpdate

At least one property must be provided.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**content** | **str** |  | [optional] 

## Example

```python
from blog_platform_sdk.models.article_update import ArticleUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleUpdate from a JSON string
article_update_instance = ArticleUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleUpdate.to_json())

# convert the object into a dict
article_update_dict = article_update_instance.to_dict()
# create an instance of ArticleUpdate from a dict
article_update_from_dict = ArticleUpdate.from_dict(article_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


