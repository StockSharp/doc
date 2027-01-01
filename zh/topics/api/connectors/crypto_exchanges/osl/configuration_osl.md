# OSL 配置

查看公开行情时，请将两个密钥字段留空。加载 OSL Global 配置时，连接器会保留配置标识符，密钥字段仍为空。

## 连接参数

- `Key` - API 访问密钥。
- `Secret` - API 私密密钥。
- `IsProfessional` (PI) - 默认显示标记为 `retailAvailable` 的有效交易对。专业投资者账户可启用 `PI`，查看标记为 `piAvailable` 的交易对。该选项不会授予交易权限。

OSL 不向普通零售客户开放交易 API。访问账户需要 OSL Hong Kong 签发的密钥。提交限价单和市价单需要 `SPOT_TRADE` 权限。下单数量以基础资产为单位。

## 官方 API 文档

- [API 访问权限](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [实时数据 (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
