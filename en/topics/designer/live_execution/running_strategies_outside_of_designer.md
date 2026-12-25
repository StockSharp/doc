# Running Strategies Outside of Designer

First, save the [diagram](../export_import/export.md) and separately record the emulator settings. The file describes the strategy, but the receiving application still needs the instrument, history, and calculation settings.

## Checking in Shell

1. In [Shell](../../shell.md) open **Emulation**, click **+** and go to the **Templates** tab.
2. Select **Import**, specify `Sma.json`, then add an instance from the list. If the template is already registered, use the existing entry.
3. Check periods 10 and 80, volume 1, and m5 candles. Specify `BTCUSDT@BNBFT` and the history from March 1 to the beginning of March 4, 2024, by UTC.
4. Start emulation. In the reference run, the tick size was 0.01 and each fill cost 0.01 in commission. For 19 fills the commission came to 0.19. The result fell from 377.32 before commission to 377.13 after commission, with a position of +1. Use the same settings in Designer to compare the results.

![Shell strategy templates before import](../../../images/designer-shell-import.png)

## Other options

The runner command through [Runner](../../runner.md) requires its installation. For more details, see [Export from Designer](../../runner/export_from_designer.md). For a custom application using the [API](../../api.md), configure strategy loading, data retrieval, and run management directly within your application.
