

# RewindRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **URI** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
|**compareAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
|**formats** | [**List&lt;FormatsEnum&gt;**](#List&lt;FormatsEnum&gt;) |  |  [optional] |
|**snapshotAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
|**summary** | **Map&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
|**highlights** | **Map&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |



## Enum: List&lt;FormatsEnum&gt;

| Name | Value |
|---- | -----|
| MARKDOWN | &quot;markdown&quot; |
| HTML | &quot;html&quot; |
| TIMELINE | &quot;timeline&quot; |
| DIFF | &quot;diff&quot; |
