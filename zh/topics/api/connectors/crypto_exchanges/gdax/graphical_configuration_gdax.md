> [!CAUTION]
> **GDAX 服务已不可用，其后继服务 Coinbase Pro 也已停止；如需连接 Coinbase，请使用当前的 Coinbase 连接器。此连接器已无法使用；文档仅保留供参考。**

# GDAX 图形化配置

对于所有 [S#](../../../../api.md) 产品，连接的图形化配置都在[连接设置窗口](../../../graphical_user_interface/connection_settings_window.md)中完成：

![API GUI 设置 GDAX](../../../../../images/api-connector-gdax-settings.png)

- **访问密钥** - API 密钥。
- **密钥** - API 私钥。
- **口令** - 口令。
- **余额** - 余额检查间隔。在存款和取款操作中需要。
- **心跳** - 用于检查服务器连接是否存活的间隔时间。默认值为1分钟。
- **重新连接设置** - 用于跟踪与交易系统设置连接的机制。([重新连接设置](../../reconnection_settings.md))

## 推荐内容

[连接器](../../../connectors.md)

[图形化配置](../../graphical_configuration.md)

[创建自己的连接器](../../creating_own_connector.md)

[保存和加载设置](../../save_and_load_settings.md)
