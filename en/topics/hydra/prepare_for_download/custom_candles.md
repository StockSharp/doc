# Custom candles

The user can select a **Custom type** of candles and independently select which candles will be built, while the candles will be built "on the fly", that is, immediately.

![hydra type candle 00 00](../../../images/hydra-type-candle-00-00.png)

Let's consider an example of such a building. **ByBit** exchange does not provide a possibility to receive candles with a Time Frame of 10 minutes.

![hydra type candle 00 01](../../../images/hydra-type-candle-00-01.png)

The sequence of obtaining such candles:

1. Select **Custom** candles
2. In the settings, we specify **TF** candles and a period of 10 minutes
3. In the **Build from** field, we specify from what the candles will be built - **Ticks** (ByBit has no order log) ![hydra type candle 00 02](../../../images/hydra-type-candle-00-02.png)
4. We set the period. As you can see, next to the candle name appeared the **Generated** indication.![hydra type candle 00 03](../../../images/hydra-type-candle-00-03.png)
5. Click on start and the data starts downloading.![hydra type candle 00 04](../../../images/hydra-type-candle-00-04.png)
6. Let's go to the candles section and [see the downloaded data](../working_with_data/view_and_export.md).![hydra type candle 00 06](../../../images/hydra-type-candle-00-06.png)

As you can see, the data has been successfully received.

Consider an example when we need to get a [RangeCandleMessage](xref:StockSharp.Messages.RangeCandleMessage):

1. Select **Custom** candles.
2. In the settings, specify the **Range** candles and the value 10.
3. In the **Build from** field, we specify from what the candles will be built - **Ticks**.![hydra type candle 00 07](../../../images/hydra-type-candle-00-07.png)
4. We set the period.
5. Click on start and the data starts downloading.![hydra type candle 00 08](../../../images/hydra-type-candle-00-08.png)
6. Let's go to the candles section and [see the downloaded data](../working_with_data/view_and_export.md).![hydra type candle 00 09](../../../images/hydra-type-candle-00-09.png)

## Set a seven-minute interval

Choose time-frame candles. Set days, hours and seconds to zero, then enter 7 in the minutes field. If you see a single field and the tick candle type is selected, the value counts trades. Check the type before saving. Choose the input data and verify coverage for the dates you need. A source that supplies 1-minute and 5-minute candles may have no 7-minute series.
