

# ResearchRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**query** | **String** | Nonempty search query. |  |
|**mode** | [**ModeEnum**](#ModeEnum) |  |  [optional] |
|**formats** | [**Set&lt;FormatsEnum&gt;**](#Set&lt;FormatsEnum&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |



## Enum: ModeEnum

| Name | Value |
|---- | -----|
| MINI | &quot;mini&quot; |
| PRO | &quot;pro&quot; |



## Enum: Set&lt;FormatsEnum&gt;

| Name | Value |
|---- | -----|
| MARKDOWN | &quot;markdown&quot; |
| TEXT | &quot;text&quot; |
| HTML | &quot;html&quot; |



