

# Usage200Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**credits** | **Integer** |  |  |
|**currency** | [**CurrencyEnum**](#CurrencyEnum) |  |  |
|**usdBalanceCents** | **Integer** |  |  |
|**plan** | **String** |  |  |
|**keyExpiresAt** | **OffsetDateTime** |  |  |
|**keyCreditLimit** | **Integer** | Lifetime credit limit, or null for unlimited keys. |  |
|**keyCreditsUsed** | **Integer** | Includes pending reservations. Null for unlimited keys. |  |



## Enum: CurrencyEnum

| Name | Value |
|---- | -----|
| USD | &quot;USD&quot; |



