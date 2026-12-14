

# CrawlRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **URI** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
|**maxPages** | **Integer** |  |  [optional] |
|**formats** | [**Set&lt;FormatsEnum&gt;**](#Set&lt;FormatsEnum&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |
|**includeRawHtml** | **Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. |  [optional] |



## Enum: Set&lt;FormatsEnum&gt;

| Name | Value |
|---- | -----|
| MARKDOWN | &quot;markdown&quot; |
| TEXT | &quot;text&quot; |
| HTML | &quot;html&quot; |



