# 在 Binance Futures Demo 上运行策略

`Sample candles` 策略图显示 Binance Futures Demo 提供的 BTCUSDT 五分钟K线。通过此示例可以检查连接、启动策略、操作图表并停止策略。

1. 在[连接设置](../connections_settings.md)中添加 [Binance](../../api/connectors/crypto_exchanges/binance.md)。启用模拟模式，选择 Futures 分区，输入模拟账户的 API 密钥和密钥密码，然后连接。
2. 在 **回测** 文件夹中右键单击 `Sample candles`，选择 **实时**。Designer 会在新选项卡中打开交易副本。

   ![示例策略右键菜单中的实时命令](../../../images/designer-example-of-live-trading-00.png)

3. 在功能区的 **实时** 选项卡中，在 **组合** 中选择模拟账户，在 **交易品种** 中选择 BTCUSDT。

   ![实时选项卡中的 BTCUSDT 和开始按钮](../../../images/designer-example-of-live-trading-01.png)

4. 单击 **开始** 并打开 **图表**。Designer 从交易平台加载 BTCUSDT 五分钟K线。

   ![策略图表上的 BTCUSDT 五分钟K线](../../../images/designer-example-of-live-trading-02.png)

5. 在图表上滚动鼠标滚轮，放大一段历史数据。

   ![运行策略时放大后的图表](../../../images/designer-example-of-live-trading-03.png)

6. 单击 **停止**。策略停止后，**开始** 按钮会重新启用。

   ![已停止的示例策略](../../../images/designer-example-of-live-trading-04.png)

## 重启后验证数据流

演示使用 `BTCUSDT@BNBFT`。等待当前五分钟K线更新。为进行二次验证，请保持图表打开，并从[策略仪表板](strategies_dashboard.md)重新启动策略。K线的时间戳和数值会显示流恢复的时间。流程图既不应提交委托，也不应改变仓位。完成操作后，请停止策略，然后断开连接。

## 另请参阅

[实时交易界面](user_interface.md)
