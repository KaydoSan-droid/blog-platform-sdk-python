# ErrorDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** |  | [optional] 
**issue** | **str** |  | [optional] 

## Example

```python
from blog_platform_sdk.models.error_details_inner import ErrorDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorDetailsInner from a JSON string
error_details_inner_instance = ErrorDetailsInner.from_json(json)
# print the JSON string representation of the object
print(ErrorDetailsInner.to_json())

# convert the object into a dict
error_details_inner_dict = error_details_inner_instance.to_dict()
# create an instance of ErrorDetailsInner from a dict
error_details_inner_from_dict = ErrorDetailsInner.from_dict(error_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


