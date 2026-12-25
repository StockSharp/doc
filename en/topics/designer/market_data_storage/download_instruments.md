# Download instruments

Clicking the **Download securities** button ![Designer_Download_instruments_button](../../../images/designer-download-instruments-button.png) opens the **Download securities** window. To download a security, enter the security code or select the **All** flag, choose the data source, and click **OK**. [Designer](../../designer.md) starts searching for securities in the selected source. All found securities are added to the securities list on the **All securities** panel. If storage is selected as the source and it already contains downloaded securities, [Designer](../../designer.md) will find all securities available in that storage. This can be useful when history for a security has already been downloaded and copied to the storage folder. By default, [Designer](../../designer.md) uses its own storage, so if you saved data to another folder, pay attention to the storage path and data format (bin or csv).

![Designer Download the tools 00](../../../images/designer-download-instruments-00.png)

Clicking the **Add connection** button opens the [Connections settings](../connections_settings.md) window.

## Verify that the instrument details were saved

In **Market Data**, select the connection and set the instrument code, for example `BTCUSDT`. Check the diagram and trading venue. For a spot pair in the example, `BTCUSDT@BNB` is used. Save the found instrument and record the price step, step, and minimum volume.

Disconnect the data source, reopen the application with automatic connection disabled and find the full instrument ID in the local list. A second search may return no new entries if the instrument is already in the list.

![Instruments found through the connection](../../../images/designer-lookup-result.png)

## See also

[Create instrument](create_instrument.md)
