# Cloud Testing

## Before submitting a cloud job

Run a short backtest locally first. Enable cloud execution. The local path and storage format no longer determine the data source. Sign in, enter at least three characters such as `SBER` in the cloud catalog and check the venue. An instrument in your local database may have no data in the cloud.

If the program asks you to log in or confirm the instrument, the calculation has not yet been sent. Before confirming, verify the dates, parameters, and service conditions. The status of the accepted task can be found on the **Cloud** tab.

![Cloud backtest option on the ribbon](../../../images/designer-cloud-toggle.png)

To test strategies in the cloud, it's necessary to first find all the instruments of interest. For this, in the **Designer**, you need to open the instrument search panel available for testing in the **Cloud** tab:

![Designer_Backtest_Cloud_01](../../../images/designer-backtest-cloud-01.png)

When you enter the instrument name in the search field and click **Search** (or press **Enter**), the StockSharp server returns suitable search results. The date ranges of historical data will also be indicated to the right of the instrument names.

This procedure needs to be done only once for each new instrument. After that, the found instruments will be saved locally on the disk, and upon restarting the **Designer**, they will already be loaded from the local storage. This step is necessary because specifying the instrument is required when launching the strategy (as well as when specifying instruments directly in the [Variable](../strategies/using_visual_designer/elements/data_sources/variable.md) block).

After this, you need to return to the strategy and enable the cloud option in the **Backtest** tab:

![Designer_Backtest_Cloud_00](../../../images/designer-backtest-cloud-00.png)

By starting the test, the strategy will be sent to the StockSharp cloud instead of being tested locally:

![Designer_Backtest_Cloud_02](../../../images/designer-backtest-cloud-02.png)

After the testing is completed, the report with results will be shown in the task waiting tab:

![Designer_Backtest_Cloud_03](../../../images/designer-backtest-cloud-03.png)

If you want to view the history of testing in the cloud, as well as see the current active tasks, open the **Tasks** panel in the **Cloud** tab:

![Designer_Backtest_Cloud_04](../../../images/designer-backtest-cloud-04.png)
