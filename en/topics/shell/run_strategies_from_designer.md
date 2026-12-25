# Run strategies from Designer

[Shell](../shell.md) can run strategies built in [Designer](../designer.md) and exported via [Export](../designer/export_import/export.md). No code needs to be written for this: the scheme is executed by the same engine as in Designer.

## Import

First, open [Simulation](user_interface/emulation.md), click the green **+** on the top panel, and select **Import** in the **Templates** window.

![Shell templates with C# and Strategy.cs selected](../../images/shell-code-templates.png)

Select the file of a scheme exported from Designer. It appears in the list next to the bundled strategies, under the name it had in Designer. Next to the list, the result of the import is shown: the scheme is imported, the import is canceled, or the import has failed, with the reason.

![Two-average diagram imported from Designer alongside built-in strategies](../../images/shell-designer-import-00.png)

Imported diagrams are saved in the Shell data directory and remain in the list after restart. To rerun a diagram, select the already added diagram.

If, after re-importing, it is indicated that the strategy is already registered, double-click on the existing row. In case of a loading error, read the full error message. For custom blocks and composite elements, verify that their types and dependencies are available to the receiving assembly. It is convenient to re-import on a clean profile where your old templates are not present.

## Launch

Run the diagram like a built-in strategy. Select it and click **OK**. On the **Parameters** tab, specify the instrument, portfolio, volume and diagram parameters. Click **Start**.

In the [Emulation](user_interface/emulation.md) area, the scheme is run on history and gives the same statistics, chart and lists of orders and trades as any other strategy.

## Example of verification

In the example for `Designer_Sma`, the `BTCUSDT@BNBFT`, portfolio `backtest`, and volume of 1 are selected. From the diagram, five-minute candles and periods of 10 and 80 are obtained. These are different values from those used in the built-in SMA strategy in [the first test](user_interface/emulation.md).

Before comparison, set the same price step for the instrument in both programs. For this example, the step is 0.01. Save the parameters and reopen them. Check two fields: the total **Volume** and the diagram parameter `Vol`. Both should remain 1.

![Diagram volume set to one and matching fills](../../images/shell-scheme-volume.png)

Open **Own trades** and compare the first fills with the original diagram. In the screenshot, the time is Moscow time. The first buy at 21:21 corresponds to 18:21 UTC.

| UTC Time | Trade | Price | Volume in Designer | Volume in Shell |
| --- | --- | ---: | ---: | ---: |
| 01.03.2024 18:21 | Buy | 61,990.60 | 1 | 1 |
| 02.03.2024 00:26 | Sell | 62,396.78 | 1 | 1 |

Compare the same interval. From March 1 to 00:00 UTC on March 31 in the original diagram and two Shell runs, all 180 trades matched in time, direction, price, and volume. If in Designer the entire March 31 is enabled, five additional trades will appear at the end of the list.

In case of discrepancies, leave the strategy in emulation mode. If the old profile already contains a volume of 10, although the diagram author specified 1, correct it according to the original diagram and rerun the test. The number of trades at different volumes may coincide.

## Recommended content

[Create strategy](create_strategy.md)

[Real-time](user_interface/real_time.md)
