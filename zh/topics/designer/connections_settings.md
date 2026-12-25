# 连接设置

## 在演示账户上测试连接

为了测试连接，打开 **通用** 选项卡，点击 **连接** 下方的箭头，选择 **连接设置**。添加 **Binance**，启用 **演示** 模式，并仅选择 **期货**。打开演示账户链接并启用演示模式是两个独立的操作。历史数据源无法测试交易连接。

当字段为空时，点击 **验证**。在表单下方会显示缺失的参数名称。请输入专为演示环境配置的API 密钥和密钥密码，并再次验证。分别保存参数并点击 **连接**。检查窗口底部的状态以及 **断开连接** 命令的出现情况。运行策略以验证连接是不必要的。

![在 Designer 中选择币安合约市场](../../images/designer-demo-sections.png)

1. 单击 **连接** ![Designer 快速访问工具栏 00](../../images/designer-quick-access-toolbar-00.png) 按钮旁的箭头，会显示 **连接设置** 按钮：

![Designer 连接设置 00](../../images/designer-connection-settings-00.png)

2. 单击 **连接设置** 按钮，会打开分为三个区域的 **连接设置** 窗口：

![Designer 连接设置 01](../../images/designer-connection-settings-01.png)

3. 单击 ![Designer 连接设置 02](../../images/designer-connection-settings-02.png) 按钮，会打开受支持连接器的下拉列表。所选连接器显示在区域 1 中。单击 ![Designer 连接设置 03](../../images/designer-connection-settings-03.png) 按钮可删除选中的连接器。 在区域 1 的第一列勾选要在单击 **连接** ![Designer 连接设置 04](../../images/designer-connection-settings-04.png) 时启动的连接器。

**市场数据** 和 **交易** 字段显示连接器是否支持市场数据和订单操作。

4. 选中 **自动连接** 复选框后，[Designer](../designer.md) 启动时会自动建立连接。

5. 区域 2 显示所选连接器的设置。有关可用选项，请参阅[连接器设置](connections_settings/connectors_settings.md)。

  > [!IMPORTANT]
  > **高级设置** 仅用于特殊情况，不建议修改。

6. 单击 **验证** 检查所选连接器。结果显示在连接设置窗口底部。

![Designer 连接设置 10](../../images/designer-connection-settings-10.png)

7. 区域 3 显示连接器可以发送或接收的消息类型。勾选所需的消息类型。

![Designer 连接设置 11](../../images/designer-connection-settings-11.png)

8. 单击 **网络设置** 按钮会打开 **代理服务器设置** 窗口：

![Designer 连接设置 13](../../images/designer-connection-settings-13.png)

## 推荐内容

[策略仪表板](live_execution/strategies_dashboard.md)
