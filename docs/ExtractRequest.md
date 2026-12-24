

# ExtractRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **URI** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
|**formats** | [**Set&lt;FormatsEnum&gt;**](#Set&lt;FormatsEnum&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |
|**includeRawHtml** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. |  [optional] |
|**schema** | **Object** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). |  [optional] |
|**snapshotAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
|**summary** | **Map&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
|**highlights** | **Map&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |



## Enum: Set&lt;FormatsEnum&gt;

| Name | Value |
|---- | -----|
| MARKDOWN | &quot;markdown&quot; |
| TEXT | &quot;text&quot; |
| HTML | &quot;html&quot; |



