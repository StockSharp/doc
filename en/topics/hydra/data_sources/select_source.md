# Select source

To add a new market data source, open the **File** menu and select **Sources**, or click the **Sources** button on the toolbar.

![hydra source choose](../../../images/hydra-source-choose.png)

A list of sources opens. You can select several at once, by clicking the check box or the name, and click **Add selected**.

![hydra source add](../../../images/hydra-source-add.png)

You can also add several instances of the same source, for example, two **ByBit** sources with different keys or different folders for downloaded data. Each instance is a separate task on the **Tasks** panel. The **Header** on the **General** tab of the source settings helps to tell them apart.

![hydra two sourse](../../../images/hydra-two-sourse.png)

In order for the source to download data after clicking the **Start** button, it should be enabled. This is done with the ![hydra source on off](../../../images/hydra-source-on-off.png) switch: every source has it on the **Tasks** panel and above the source instruments table (**Enabled**). The source can be enabled before or after adding instruments.

An unnecessary source is deleted with the **Delete** command in the context menu of the source on the **Tasks** panel.

The source settings are on the **Task settings** tab to the right of the instruments table. The **Connection** tab has what the source cannot connect without: keys, address and so on; the **General** tab has the rest. The **Advanced settings** link shows all the parameters of the source, not only the basic ones.

![hydra setting source button](../../../images/hydra-setting-source-button.png)

Common settings for all sources can be found in the [Common connection settings](common_connection_settings.md) item.

Each connection has its own characteristics. The link [List of connectors](../data_sources.md) provides a list of connectors and their settings.

**Watch [video tutorial](../videos/sources_samples.md)**

## Two instances of the same source

Assign different names to instances based on their purpose, for example "Archive 5 minutes" and "Current Day". For each instance, verify the list of instruments, time period, and real-time data retrieval. Before starting, leave only the required task enabled. The name in the header of the open panel and the checkbox in the task list correspond to different actions.
