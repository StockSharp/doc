# Instruments list

For a number of sources, it is possible to make settings for downloading the necessary securities.

Let's take an example of downloading securities from the **ByBit** source:

1. Click **Download securities**. By default, the **All** item is selected - all instruments of the source will be downloaded.![hydra choose securitiy](../../../images/hydra-choose-security.png)
2. Clear the **All** mark and select **Extra conditions**. After that, a list of advanced settings for the downloaded security will open; the **Common** mark returns the short list.![hydra choose securitiy 00](../../../images/hydra-choose-security-00.png)
3. You need to download the instruments whose code contains BTC. To do this, we specify BTC in the **Code** field and click **OK**.![hydra choose securitiy 01](../../../images/hydra-choose-security-01.png)

   After that, the [Hydra](../../hydra.md) program will download all the securities that meet the specified parameters and report how many of them are new. ![hydra choose securitiy 02](../../../images/hydra-choose-security-02.png)![hydra choose securitiy 03](../../../images/hydra-choose-security-03.png)

Setting allows the user to select various parameters for the downloaded security. 

So, for example, the user can select:

- **Price and volume step**
- **Minimum and maximum volumes**
- **External ID** ![hydra choose securitiy 04](../../../images/hydra-choose-security-04.png)
- For options, it allows setting the **Underlying Asset** and **Asset Type** (type of the underlying security). ![hydra choose securitiy 05](../../../images/hydra-choose-security-05.png)

## How to select one pair on the desired market

In the instrument picker, the left table shows available instruments and the right table contains your selection for this task. Enter a symbol above the left table to filter the local catalog. The **Only** checkbox with the source name restricts the list further. If there are no matches, clear the checkbox and check the venue.

1. If the instrument is not yet in the reference list, click **Download**. To request a specific code, uncheck **All** and set a search condition at the source.
2. After the search is complete, compare **Code**, **Board**, and **Type**. In the example of Binance, the code matches between the spot pair `BTCUSDT@BNB` and the futures pair `BTCUSDT@BNBFT`.
3. Move the required row to the right using the right arrow. Check the right table and click **OK**. Updating the reference book does not itself add the instrument to the task.

![BTCUSDT on the BNB spot market selected on the right](../../../images/hydra-pick-one-market.png)

After returning to the task, specify the data type and period for the added row. When multiple rows are selected, the parameters are applied to all of them immediately.

**Watch [video tutorial](../videos/instruments_downloading.md)**
