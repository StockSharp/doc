# OSL 图形化配置

对于所有 [S#](../../../../api.md) 产品，连接的图形化配置都在[连接设置窗口](../../../graphical_user_interface/connection_settings_window.md)中完成。

在连接设置中选择 **OSL** 并连接。搜索 `BTCUSD@OSL`，然后打开订单簿。

查看公开行情时，请将两个密钥字段留空。加载 OSL Global 配置时，连接器会保留配置标识符，密钥字段仍为空。

- `Key` - API 访问密钥。
- `Secret` - API 私密密钥。
- `IsProfessional` (PI) - 默认显示标记为 `retailAvailable` 的有效交易对。专业投资者账户可启用 `PI`，查看标记为 `piAvailable` 的交易对。该选项不会授予交易权限。

## 另请参阅

[连接器](../../../connectors.md)

[图形化配置](../../graphical_configuration.md)

[创建您自己的连接器](../../creating_own_connector.md)

[保存和加载设置](../../save_and_load_settings.md)
