# Code editor and debugger

Why did the strategy skip a trade on a particular candle? In the desktop edition of Designer (Avalonia), pause a local backtest and inspect the indicator values at the decision point. You can debug strategies written in C#, F# and Python.

## Check a moving average signal

1. Open the C# example `SmaStrategy` under **Backtest**. By default, the short moving average uses 30 candles and the long one uses 80.

2. In the backtest settings, choose local storage, the data format, an instrument and a date range with history. Clear **Cloud** and check the `CandleType` time frame. The default is one minute.

3. Find `OnProcess` in the source code. Put the caret on the following line and press **F9**, or click the margin to the left of the line number.

   ```csharp
   var isShortLessThenLong = shortValue < longValue;
   ```

4. Click inside the editor and press **F5**. When the strategy processes a closed candle, execution pauses before the comparison. The call stack and local variables appear on the right.

5. Select `shortValue < longValue` and press **Ctrl+Alt+Q** to add the comparison to the watch list. Add `shortValue` and `longValue` separately to see both averages. Press **Enter** after typing each expression.

6. Press **F10**. The local variable `isShortLessThenLong` now holds the result. Press **F5** to continue to the next breakpoint hit.

A result of `true` means that the short average is below the long one. The signal depends on whether the result changed since the previous candle. On the first call the strategy just remembers the result. If it stays the same, this rule produces no new order.

## Stop only on candles of interest

Press **Shift+F9** on the comparison line and enter `shortValue < longValue`. Execution now pauses only when the short average is below the long one. To catch the crossover itself, set a breakpoint on the line that calculates `direction` inside `else if (_isShortLessThenLong != isShortLessThenLong)`.

For a reproducible example, use one-minute `BTCUSDT@BNBFT` candles for March 1–4, 2024. On one candle in our run, `shortValue` was `61509.01` and `longValue` was `61512.90875`. Hover over `<` to see `true`.

![Comparison breakpoint with both moving averages and the expression result](../../../../images/designer-watch-sma-expression.png)

![Designer paused at the comparison with both averages and the result in Watch.](../../../../images/designer-code-debugger.png)

**Watch** shows the value and type of each expression. When a value changes, its row is highlighted. Hover over the new value to see the previous one.

Double-click a row in **Locals** to add it to **Watch**. In the watch list, **F2** edits the expression, **Ctrl+C** copies its value, and **Delete** removes the row.

Press **F5** to continue to the line that assigns `direction`. Press **F10** and check that `direction` becomes `Sell`.

A red circle marks a breakpoint. A white dot inside means it has a condition. A hollow circle during debugging means the debugger could not bind the breakpoint to executable code. Move it from a comment or blank line to a statement. Press **F9** again to remove it.

## Debugger shortcuts

Click inside the editor first. When another Designer panel has focus, **F5** may start a regular backtest. The source is read-only during debugging.

| Shortcut | Action |
| --- | --- |
| **F9** | Toggle a breakpoint |
| **Shift+F9** | Set a breakpoint condition |
| **Ctrl+Alt+Q** | Open Watch and add the selected expression |
| **F5** | Start or continue to the next stop |
| **F10** | Step over a call |
| **F11** | Step into a call |
| **Shift+F11** | Step out of the current method |
| **Shift+F5** | Stop debugging |
| **Ctrl+Shift+F5** | Restart debugging |

## Editing code

| Shortcut | Action |
| --- | --- |
| **Ctrl+G** | Go to a line by number |
| **Ctrl+Space** | Show completions |
| **Ctrl+Shift+Space** | Show parameter hints |
| **F12 / Ctrl+click** | Go to definition |
| **Shift+F12** | Find references |
| **F2** | Preview a symbol rename |
| **Ctrl+.** | Show quick fixes |
| **Shift+Alt+F** | Format the document |
| **Ctrl+Shift+P** | Open the command palette |
| **Ctrl+mouse wheel** | Change the font size |
| **Ctrl+0** | Reset the font size |

In C#, type `foreach` and press **Tab** twice to insert a loop. Use **Tab** to move between the fields. Typing `}` formats the block. The available suggestions and fixes depend on the language.

## If execution never pauses

Check the **Error List**. Double-click an error to go to its line. Verify that the backtest is local, the end date is later than the start date and the instrument has history of the requested type. Try a breakpoint on the first statement in `OnStarted2`. If that works but `OnProcess` never runs, check the candle subscription and date range.

[Debug a strategy in Shell](../../../shell/create_strategy.md)
