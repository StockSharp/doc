# Reset settings

If one panel has disappeared, first open it from the ribbon or [restore to the workspace](../user_interface/workspace.md). A full reset will affect other settings as well.

1. Stop backtests and disconnect from trading. Close Designer and back up the [settings folder](settings_directory.md).
2. Restart Designer. On the **Common** tab, open the menu next to **Settings** and choose **Reset settings**.
3. Choose **No** to keep your layout. **Yes** resets the settings and restarts Designer.

![Settings reset confirmation with the file name](../../../images/designer-reset-dialog.png)

In the Avalonia version, reset affects `settings.json`, platform settings, and logging. Window position, open tabs composition, and chart states may change. Reconnection settings might need to be reconfigured. Saved strategies, custom elements, indicators, instrument reference, and history files remain in the profile. An empty workspace after restart does not mean loss of diagrams. Open **Schemas → Backtest** and select the required row.

## How to restore your layout

Close Designer, save the new version of `settings.json` separately, and restore the previous file from a copy of this profile. In doing so, other settings from the file will also be restored. Before restarting, take into account the automatic connection settings. Check the active document, panel widths, path to history, and connection status.
