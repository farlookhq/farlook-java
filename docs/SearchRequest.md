

# SearchRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**query** | **String** | Nonempty search query. |  |
|**searchDepth** | [**SearchDepthEnum**](#SearchDepthEnum) |  |  [optional] |
|**maxResults** | **Integer** | Maximum number of results. |  [optional] |
|**formats** | [**Set&lt;FormatsEnum&gt;**](#Set&lt;FormatsEnum&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |



## Enum: SearchDepthEnum

| Name | Value |
|---- | -----|
| BASIC | &quot;basic&quot; |
| ADVANCED | &quot;advanced&quot; |



## Enum: Set&lt;FormatsEnum&gt;

| Name | Value |
|---- | -----|
| MARKDOWN | &quot;markdown&quot; |
| TEXT | &quot;text&quot; |
| HTML | &quot;html&quot; |



