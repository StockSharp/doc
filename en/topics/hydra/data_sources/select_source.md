# Select source

To add a new market data source, open the **File** menu and select **Sources**, or click the **Sources** button on the toolbar.

![File → Sources](../../../images/hydra-source-choose.png)

A list of sources opens. You can select several at once, by clicking the check box or the name, and click **Add selected**.

![Sources • ByBit](../../../images/hydra-source-add.png)

You can add the same source more than once. Each instance has its own securities, dates and connection settings. To tell tasks apart, give each a name in **General → Header**.

![ByBit A / ByBit B](../../../images/hydra-two-sourse.png)

In order for the source to download data after clicking the **Start** button, it should be enabled. This is done with the ![hydra source on off](../../../images/hydra-source-on-off.png) switch: every source has it on the **Tasks** panel and above the source instruments table (**Enabled**). The source can be enabled before or after adding instruments.

An unnecessary source is deleted with the **Delete** command in the context menu of the source on the **Tasks** panel.

Select **Connection** in the right pane to see the connector settings. ByBit shows the key, secret, demo mode, market segments and address. Other sources may offer different settings.

![ByBit • Connection](../../../images/hydra-setting-source-button.png)

Common settings for all sources can be found in the [Common connection settings](common_connection_settings.md) item.

Each connection has its own characteristics. The link [List of connectors](../data_sources.md) provides a list of connectors and their settings.

**Watch [video tutorial](../videos/sources_samples.md)**

## Two instances of the same source

In the screenshot, **ByBit A** is enabled and **ByBit B** is disabled. Clicking **Start** will run only the first task. Switching tabs lets you inspect another task without changing its state.
