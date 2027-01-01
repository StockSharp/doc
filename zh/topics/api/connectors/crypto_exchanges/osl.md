# OSL

**OSL** 连接器接入 OSL Hong Kong ProTrade 现货市场。选择 `BTCUSD@OSL` 或 `BTCHKD@OSL` 即可查看公开行情，无需 API 密钥。

连接器通过 WebSocket 接收报价、逐笔成交和每侧最多 15 档的订单簿快照，通过 REST 获取交易品种和 K 线，以及提交和撤销订单。余额变动、订单状态和账户成交信息通过 WebSocket 推送。

OSL 不向普通零售客户开放交易 API。访问账户需要 OSL Hong Kong 签发的密钥。提交限价单和市价单需要 `SPOT_TRADE` 权限。下单数量以基础资产为单位。

## 另请参阅

[连接器](../../connectors.md)

[图形化配置](../graphical_configuration.md)

[保存和加载设置](../save_and_load_settings.md)

[创建您自己的连接器](../creating_own_connector.md)

[订单](../../orders_management.md)

[创建新订单](../../orders_management/create_new_order.md)
