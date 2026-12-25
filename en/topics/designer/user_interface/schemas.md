# Diagram Panel

On the **Common** tab, click **Schemas**. Select the folder, then double-click the name of the strategy or element. The editor will open in the center. If several examples have the same name, compare their icons and descriptions. For example, the **Sma** schema has an icon with connected blocks.

![Full strategy description on one line](../../../images/designer-single-line-description.png)

## Search and Description

Click in the tree and press **Ctrl+F**. The search considers the name, description, identifier, and type. Press **Esc** to close the search bar and view the entire tree again.

The **Description** column adjusts width based on content. Long text remains on a single line. If only a portion is visible, expand the panel or scroll horizontally. To edit the description, double-click the cell, enter text, and press **Enter**. Strategy parameter values remain unchanged.

## How to test an idea on copies

1. In the **Backtest** folder, find the stopped diagram **Sma**. Right-click it and select **Copy**.
2. Open the context menu on the new row, choose **Rename**, enter **SMA Trial** and press **Enter**. Check the name in the tree and on the editor tab.

![New strategy copy in the backtest tree](../../../images/designer-strategy-copy.png)

3. On the tab for the copy, select the upper moving average. Change the period from 20 to 15. Open the original diagram and select the same indicator. Its period should still be 20.
4. To remove the trial version, locate it by the word **Trial**. Compare the highlighted line with the tab header and select **Delete** from the context menu of this line. Press **Esc** and verify that the original diagram remains.

## What is stored in the folders

| Folder | What you can do in it |
| --- | --- |
| **Backtest** | Create a strategy [from blocks](../strategies/using_visual_designer.md), [write code](../strategies/using_code.md) or [load a library](../strategies/using_dll.md). |
| **Live** | Open the [copy for live trading](../live_execution/getting_started.md), check the instrument and portfolio, and start or stop the strategy. |
| **Own elements** | Assemble [composite block](../strategies/using_visual_designer/composite_elements.md). It will appear in the corresponding palette group. Multiple instances of the block can be used on a single diagram with different parameters. |
| **Indicators** | Write an [indicator in the editor](../strategies/using_code/csharp/create_own_indicator.md) or [load a DLL](../strategies/using_dll/create_element_and_indicator.md). To use it on a diagram, select its type in the block [Indicator](../strategies/using_visual_designer/elements/common/indicator.md) settings. |
| **Remotely** | Open a strategy on the server, start or stop it. You can close a position for an actively running strategy. |

## How to add an element

Right-click the desired folder and select **Add**. For a strategy, you can also choose **Common → Add → Strategy**. The available tabs depend on the element type. For example, for an indicator, the tabs include code and DLL.

    ![Choosing how to create a strategy](../../../images/designer-panel-circuits-04.png)

If on the **DLL** tab the **OK** button is unavailable, read the message below the tabs. Verify that the library is loaded and contains the appropriate type.

## See Also

[Logs Panel](logs.md)
