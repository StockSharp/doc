# 连接器配置：StockData.org

[注册账号](https://stocksharp.com/s/idsFwJEs/)

连接 StockData.org 前，请配置以下适配器属性。该列表已根据 [StockDataOrgMessageAdapter](xref:StockSharp.StockDataOrg.StockDataOrgMessageAdapter) 的实现进行核对。

## 基本设置

连接编辑器会优先显示这些设置。

- `Token` (`SecureString`)
- `Address` (`Uri`)

## 高级设置

这些属性用于控制端点、筛选条件、限制以及提供商特有的其他行为。

- `ExtendedHours` (`bool`)
- `AdjustedIntraday` (`bool`)
- `NewsLanguage` (`string`)
- `NewsPageSize` (`int`)
- `MaxRequests` (`int`)
- `QuoteTimeZoneId` (`string`)

## 另请参阅

[图形化配置](graphical_configuration_stockdata_org.md)

[适配器初始化](adapter_initialization_stockdata_org.md)
