# Candles

Hydra can generate candles from downloaded trades and export the results. The candle generation guide explains how to select a candle type and its parameters before working with the resulting data.

See [Candle generation](../candles_generation.md) section.

## How to read a saved day

Open **Market Data → Candles**. Select `BTCUSDT@BNB` and a day for which the source has saved data. Set the interval to 5 minutes, choose **Build from → Do not build** and click **Find**. If the interval stays at 1 minute and the disk contains only five-minute candles, you will see **No data**.

![Opening time, prices, volume and state of five-minute candles](../../../../images/hydra-five-minute-bars.png)

For trading without interruption, a day from 00:00 to 23:55 UTC contains 288 five-minute intervals. In Moscow time, this corresponds to 03:00 to 02:55 of the next day. The date change at the end of the table is due to the time zone.

## Verify a fifteen-minute interval

Take three completed candles starting at 03:00, 03:05 and 03:10. Use the first open and the last close. Take the highest high and the lowest low, then add all three volumes. Compare these five values with the fifteen-minute candle at 03:00. All 96 intervals matched on the sample day.
