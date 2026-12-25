# Export

The Designer allows you to export any type of data: strategies, blocks, and indicators. There are several ways to export:

- In the **Schemes** panel, right-click on the strategy, block, or indicator. In the menu that appears, select **Export**.
- On the **Common** tab, press the **Export** button:

![Designer Export strategies 00](../../../images/designer-export-strategies-00.png)

After pressing **Export**, depending on the content type, a window will appear:

- for a [scheme](../strategies/using_visual_designer.md):

  ![Designer Export strategies 01](../../../images/designer-export-strategies-01.png)

  - scheme - export the scheme as is. The **Standalone** mode is required for schemes that use their own elements or indicators. In this case, all inner elements will be exported within the strategy diagram.
  - code - convert the scheme into C# code.
  - DLL - compile the diagram into a DLL. The compiled code will be saved to the file.

- for [code](../strategies/using_code.md):

  ![Designer Export strategies 02](../../../images/designer-export-strategies-02.png)

  - scheme - export the code as a JSON file, which will include both the code itself and the references needed for compiling this code.
  - code - export the code as is.
  - DLL - compile the code into a DLL. The compiled code will be saved into the file.

- for a [dll](../strategies/using_dll.md) a file selection window will appear.

## How to move a diagram to a clean profile

If your block is not available on another computer, select **Diagram** and enable **Standalone**. Without this checkbox, the diagram may reference an element that exists only in the original profile. It's convenient to check the file via [import](import.md) into a separate profile. The tree should display both the strategy and the custom element. For backtesting, separately select the instrument and the history storage.

When moving to Shell, verify the parameters after reopening. Match the first fills by time, direction, price, and volume. An example of such a check is provided in [Designer diagram section in Shell](../../shell/run_strategies_from_designer.md).

## How to verify the export result

Save three versions of one configuration. **Diagram** is needed for further editing of blocks, **Code** — for working with program text, **DLL** — for loading a pre-built type. Check the diagram with custom elements using the **Standalone** checkbox in a separate profile.

Compare the original diagram with the compiled source and the loaded library. The test used `BTCUSDT@BNBFT` history from March 1 to the start of March 4, 2024. With identical emulator settings and zero commission, each run produced 19 fills, a final position of +1 and a result of 375.70. Compare the side, price and quantity of every fill as well. If you change the tick size, commission or execution rules, repeat the reference run.

![Exporting the diagram as source code](../../../images/designer-scheme-export.png)

## See Also

[Running Strategies Outside of Designer](../live_execution/running_strategies_outside_of_designer.md)
