# 交易品种映射

请参阅[匹配交易品种与连接](../instruments_and_boards/matching_instruments_connections.md)。

## 向客户端发送不同的交易所代码

在**交易品种和连接**面板中，选择**Hydra作为服务器**。前两列定义了客户端的代码和交易场所；右侧的两列指定了适配器中的交易品种和交易场所。即使交易品种代码相同，也需填写这两组字段。

![客户端 BTCUSDT@DEMO 映射到适配器 BTCUSDT@BNB](../../../images/hydra-server-symbol-map.png)

保持对应关系。从客户端请求参考数据，然后请求已知日期的代码为 `BTCUSDT@DEMO` 的数据。将K线与原始系列 `BTCUSDT@BNB` 进行对比。为验证，请求一个未添加到表中的交易品种。其交易所应保持不变。
