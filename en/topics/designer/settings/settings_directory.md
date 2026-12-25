# Profile and manual data recovery

## Where are the files stored?

The Avalonia version typically stores the profile in **Documents → StockSharp → DesignerAvalonia**. The WPF version uses **Documents → StockSharp → Designer**. If the Avalonia folders do not exist, the program may migrate data from the existing WPF profile upon startup. The program and profile are located in different directories. For [update](../update_to_the_new_version.md), use the Installer.

| File or folder | Purpose |
|---|---|
| `Backtest`, `Live`, `Remote`, `Optimization` | Configurations for backtesting, live trading, remote runs and optimization |
| `Custom`, `Indicator` | Custom elements and indicators |
| `settings.json` | Layout, application settings, and connections |
| `platform_config.json`, `logManager.json` | Platform settings and log records |
| `Logs` | Log files when written to this folder |
| `exchange.csv`, `exchangeboard.csv`, `security.csv` | Exchanges, trading venues and instruments |
| `portfolio.csv`, `position.csv` | Portfolio and position data when using these files |
| `Storage` | Local history, if this is the selected storage directory |

## Restore one configuration

To correct the label, it is sufficient to edit the [description in the table](../user_interface/schemas.md). If the card itself is corrupted, a saved copy of it will be required.

1. Stop calculations, disconnect from trading, and close Designer. Save the entire current profile in a secure location. If the history is stored separately, note its path.
2. Compare the file in `Backtest` with its backup copy. Verify the external `Id`, the `Description`, and the name of the diagram. The identifier of the nested composition and the configuration identifier serve different purposes.
3. Check the differences. When replacing the entire file, previous parameters, connections, and source code will be restored. If they are needed in their current form, save both versions separately.
4. Restore only the required file under its original name. After launching, verify the strategy's name and properties, adjacent lines, and history availability.

![Diagram name and composition ID in the configuration file](../../../images/designer-configuration-identity.png)

In the trial version, the description specified a volume of 25, while the actual variable value was 1. After restoring one card from an archive, both values matched. The workspace settings were not replaced during this process. To pass a strategy to another person, use [export](../export_import/export.md). Do not share the profile with connection data.
