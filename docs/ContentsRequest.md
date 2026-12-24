

# ContentsRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**ids** | **List&lt;URI&gt;** |  |  |
|**text** | **Boolean** |  |  [optional] |
|**snapshotAsOf** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  |
|**summary** | **Map&lt;String, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
|**highlights** | **Map&lt;String, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |
