# 控制面板

该服务用于通过 Telegram 机器人管理交易策略和交易机器人。

配置前，请先完成[机器人授权流程](authorization.md)。

授权完成后即可使用机器人。为了让机器人识别您的策略，还需要执行以下操作：

 - 使用 [Designer](../designer.md) 时，在云面板中启用远程模式：

  ![控制面板 01](../../images/designer-ribbon.png)

  所有以 **实盘** 模式运行的策略都会自动传送到 Telegram 机器人，之后即可通过手机进行控制。

  在 [StockSharpBot](https://t.me/StockSharpBot) 中选择 /apps 命令，查看所有程序的列表：

  ![控制面板 02](../../images/telegram-control-apps.png)

  选择所需程序后，可以查看其中的策略及其控制项：

  ![控制面板 03](../../images/telegram-control-app.png)

  ![控制面板 04](../../images/telegram-control-strategies.png)

  ![控制面板 05](../../images/telegram-control-strategy.png)

 - 使用 [Shell](../shell.md) 时，请在主窗口的命令栏中打开 **远程** 开关，并在所需策略的设置中允许远程控制。详细说明请参阅[远程控制](../shell/remote_control.md)。
 - 使用 [Hydra](../hydra.md) 时，执行与 [Designer](../designer.md) 类似的操作。通过与 [Hydra](../hydra.md) 集成，可以管理市场数据下载并监控数量统计信息。

  ![控制面板 06](../../images/telegram-hydra.png)
  ![控制面板 07](../../images/telegram-hydra-statistics.png)

 - 使用 [S#](../api.md) 时，可以参考 [Shell](../shell.md) 中的代码完成集成。由于 [S#](../api.md) 支持跨平台运行，您的交易机器人可以在任意操作系统上运行。
