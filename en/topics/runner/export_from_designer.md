
# Export from Designer

**Runner** allows you to run strategies created in [Designer](../designer.md). This is the most convenient way to set up **Runner** as all configurations are done visually.

To export a strategy from [Designer](../designer.md):

- Select the desired strategy in the tree, right-click it, and choose the **Runner** menu item:

  ![Designer_Runner_1](../../images/designer_runner_1.png)

- In the window that opens, select an empty export folder and at least one connection. You can also configure [Telegram](../telegram_services.md) alerts and control.

  ![Runner export options in Designer](../../images/designer_runner_2.png)

  The **Alerts** check box enables messages about the trading progress to the Telegram channel selected under it. The **Bot** check box allows managing the strategy via the Telegram bot (it is available if the account has robots), and the **Orders**, **Trades**, **Positions** and **Equity** check boxes under it select what the bot sends about this strategy.

The following files will be copied to the selected export directory:

- connector.json - a file containing connection settings
- params.json - a file containing strategy parameters
- start.bat - a bat file with a command line already written for quick **Runner** startup
- strategy.json - a file containing the strategy
- telegram.json - a file containing settings for integration with [Telegram](../telegram_services.md)
