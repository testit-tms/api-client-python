# AutoTestSearchApiModelFilter

Object containing different filters to adjust search

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_ids** | **[str], none_type** | Specifies an autotest projects IDs to search for | [optional] 
**external_ids** | **[str], none_type** | Specifies an autotest external IDs to search for | [optional] 
**global_ids** | **[int], none_type** | Specifies an autotest global IDs to search for | [optional] 
**name** | **str, none_type** | Specifies an autotest name to search for | [optional] 
**is_flaky** | **bool, none_type** | Specifies an autotest flaky status to search for | [optional] 
**must_be_approved** | **bool, none_type** | Specifies an autotest unapproved changes status to search for | [optional] 
**stability_percentage** | [**AutoTestFilterApiModelStabilityPercentage**](AutoTestFilterApiModelStabilityPercentage.md) |  | [optional] 
**created_date** | [**AutoTestFilterApiModelCreatedDate**](AutoTestFilterApiModelCreatedDate.md) |  | [optional] 
**created_by_ids** | **[str], none_type** | Specifies an autotest creator IDs to search for | [optional] 
**modified_date** | [**AutoTestFilterApiModelModifiedDate**](AutoTestFilterApiModelModifiedDate.md) |  | [optional] 
**modified_by_ids** | **[str], none_type** | Specifies an autotest last editor IDs to search for | [optional] 
**is_deleted** | **bool, none_type** | Specifies an autotest deleted status to search for | [optional] 
**namespace** | **str, none_type** | Specifies an autotest namespace to search for | [optional] 
**is_empty_namespace** | **bool, none_type** | Specifies an autotest namespace name presence status to search for | [optional] 
**class_name** | **str, none_type** | Specifies an autotest class name to search for | [optional] 
**is_empty_class_name** | **bool, none_type** | Specifies an autotest class name presence status to search for | [optional] 
**last_test_result_outcome** | [**AutotestResultOutcome**](AutotestResultOutcome.md) |  | [optional] 
**last_test_result_status_codes** | **[str], none_type** | Specifies an autotest status codes of the last test result to search for | [optional] 
**external_key** | **str, none_type** | Specifies an autotest external key to search for | [optional] 
**last_test_result_configuration_ids** | **[str], none_type** | Specifies an autotest configuration IDs of the last test result to search for | [optional] 
**tags** | **[str], none_type** | Specifies an autotest tags to search for | [optional] 
**exclude_tags** | **[str], none_type** | Specifies an autotest tags to exclude | [optional] 
**layers** | **[str], none_type** | Specifies auto test layers to search for | [optional] 
**layer_sources** | [**[LayerSource], none_type**](LayerSource.md) | Specifies list of auto test layer sources to search for | [optional] 
**auto_test_case_ids** | **[str], none_type** | Specifies auto test case IDs to search for | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


