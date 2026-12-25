# Risk management

In the **Risks** panel, you can set risk control settings. The panel is opened with the **View → Risks** item of the [main menu](ribbon.md).

To add a **Risk-rule**, select its type in the list under the table and click the **Add rule** button. The rule appears in the table, and its settings appear on the right: the trigger condition for the **Risk-rule** and the action (Close positions, Stop trading, Cancel orders), which will be executed when the condition is triggered. The description of the selected rule is shown under the settings. The **Delete rule** button deletes the selected rules.

![Terminal Risk Rule](../../../images/terminal-risk-rule.png)

The rules are checked by the Terminal connection — on the orders, trades and portfolio data that pass through it. The set of rules is saved between program launches.

The list of risk rules and their description is available in the section [Risk management](../../designer/user_interface/risk_management.md).

## Test the threshold of a volume limit

Select **Order volume**, set it to 2, and choose the action **Stop trading**. For playback, use an isolated emulator. In the control test, a local message receiver was placed behind the risk adapter. Orders were not sent to the exchange.

![Order size of two and the stop trading action](../../../images/terminal-risk-order-volume.png)

| Request | Volume | What happened in the backtest |
| ---: | ---: | --- |
| 1 | 1.99 | The order passed the check |
| 2 | 2.00 | The rule triggered and the adapter rejected this order |
| 3 | 2.01 | The order was rejected while the block was active |
| 4 | 1.99 | The rule lifted the block and the order passed the check |
| 5 | 2.01 | The rule triggered again and the adapter rejected the order |

**The threshold is inclusive.** Only requests 1 and 4 reached the receiver in this example. With a threshold of 2, the adapter rejects both new orders and replacements with a specified volume of two units or more. You can still cancel orders. A threshold of zero disables this rule.

The block is lifted at the next valid order, if trading is not restricted by another rule. To verify your build, match the messages in the [log](logs.md) with the responses by request number. In older builds, the first order that caused a stop might have passed. Check both the first trigger on request 2 and the re-trigger on request 5.
