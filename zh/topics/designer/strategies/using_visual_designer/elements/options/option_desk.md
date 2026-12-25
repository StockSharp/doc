# 期权面板

![Designer 期权面板 00](../../../../../../images/designer-options-board-00.png)

该模块用于显示期权面板。

要显示 **期权工作台**，需要添加 **期权工作台** 图形组件。

### 输入端口

- **模型** – 计算模型（例如 Black-Scholes）。

![Designer 期权面板 01](../../../../../../images/designer-options-board-01.png)

![Designer 期权面板 02](../../../../../../images/designer-options-board-02.png)

## 单行敲击的期权链

将选定的[选项](strikes.md)传递给篮子并连接板。启动前，添加相应的图形组件。接收到列表后，板本身会请求其交易品种的数据。

选择同一个行权价，对看涨和看跌期权分别用卖价减去买价，计算买卖价差。示例中的结果依次为 380 和 320。将输入列表限定为看涨期权，确认看跌期权一侧为空。

![期权链中的看涨和看跌期权报价](../../../../../../images/designer-option-desk.png)

## 推荐内容

[期权持仓图表](chart_positions.md)
