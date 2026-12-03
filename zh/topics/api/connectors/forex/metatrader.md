# MetaTrader

[StockSharp](../../../api.md) 通过专用连接器与 MT4 和 MT5 终端集成。要安装这些连接器，请使用 [安装程序](../../../installer.md)（更多详情，请参见 [安装和卸载程序](../../../installer/install_and_remove_apps.md)）。

两个连接器的使用方法相同，因此下面是连接到 MT5 的操作说明：

## 设置 MT 连接器

> [!视频 https://www.youtube.com/embed/qGnIa7YIS5Q]

1. 在 [安装程序](../../../installer.md) 中选择 MT 连接器并开始安装过程。

   ![MT 安装 1](../../../../images/metatrader-install-1.png)

2. [安装程序](../../../installer.md) 会询问要将连接器安装到哪个文件夹（必须安装在 Experts 文件夹中）。

   ![MT 安装 2](../../../../images/metatrader-install-2.png)

3. 如果安装了多个终端，您需要选择要安装连接器的终端。

   ![MT 安装 3](../../../../images/metatrader-install-3.png)

4. 选择所需的终端后，将显示到专家文件夹的路径。

   ![MT 安装 4](../../../../images/metatrader-install-4.png)

   > [!TIP]
   > - 如果路径无法自动确定，您需要通过目录搜索手动选择它 *C:\Users\%用户名%\AppData\Roaming\MetaQuotes\Terminal\%多字母数字%\MQL4\Experts\*（对于MT5，路径将包含MQL5）。

5. 完成安装并等待安装结束。在安装结束时，[安装程序](../../../installer.md)会提示您现在需要配置终端。为此，请启动 MT 终端并连接到交易。
6. 在工具->选项菜单中，选择 **专家顾问** 标签，并确保已启用外部 DLL 交易的权限（**允许 DLL 导入**）：![MetaTrader 截图 1](../../../../images/metatrader-1.png)
7. 如果在安装连接器（步骤2）期间终端正在运行，您需要通过右键单击“专家”并从菜单中选择**刷新**来刷新专家列表：

   ![MetaTrader 截图 2](../../../../images/metatrader-2.png)

8. 选择 S# 专家，右键点击并从菜单中选择 **附加到图表**：

   ![MetaTrader 截图 3](../../../../images/metatrader-3.png)

9. 将会出现一个设置窗口，您可以在其中设置登录密码（默认启用匿名授权），以及连接地址（如果同时连接多个终端，地址必须包含唯一的端口）。
10. 图表的右上角应该出现一个笑脸图标（第一个遇到的）：

    ![MetaTrader 截图 4](../../../../images/metatrader-4.png)

    此外，专家日志窗口中应显示脚本成功启动的信息以及交易品种数量。
11. 如果未获取 MT4 或 MT5 许可证，日志中将出现类似以下的行：

    ![MetaTrader 截图 5](../../../../images/metatrader-5.png)

12. 在 [Terminal](../../../terminal.md) 中打开连接设置，添加用于交易和市场数据的 MetaTrader 适配器。两者均使用 [FIX 协议](../common/fix_protocol.md)。截图中的 MT4 使用 `127.0.0.1:23000`。MT5 的默认端口为 `23001`。

    ![Terminal 中的 MetaTrader 交易连接](../../../../images/metatrader-6.png)![Terminal 中的 MetaTrader 市场数据连接](../../../../images/metatrader-7.png)

    在 [Designer](../../../designer.md)、[Hydra](../../../hydra.md) 或任何 API 程序中也需要进行类似设置。

    如果使用匿名授权（上一项），登录名和密码留空。如果多个机器人同时连接 MT，则必须为不同连接指定唯一的登录名，以便区分这些连接。

    > [!TIP]
    > - 在将 StockSharp 连接到 MetaTrader 之前，必须先启动脚本，并在需要该连接期间保持脚本运行。
    > - 要在 StockSharp 中查看历史K线，需要先从 MetaTrader 服务器下载它们。具体操作请参阅 MetaTrader 文档。

    连接后，打开[交易品种](../../../terminal/user_interface/components/instruments.md)和[投资组合](../../../terminal/user_interface/portfolios.md)面板，查看连接返回的交易品种和账户。

13. 如果发生错误，连接器日志将被保留，可在文件夹 **Experts\\StockSharp\\Data\\Log** 中找到：

    ![MetaTrader 截图 9](../../../../images/metatrader-9.png)
