# Index

With [Hydra](../../hydra.md), you can create your own index.

Select the **Securities** item in the **Market Data** menu, and the **Securities** panel appears.

Before creating the **Index**, check which market data is available. Select the path where the data is stored and sequentially view the instruments that should participate in the calculation of the index. If there are gaps, download the necessary market data from a supported data source.

![HydraGluingCheckData](../../../images/hydra-continuous-futures-check-data.png)

As an example, consider the instrument ratio index AAPL@NYSE\/GOOG@NYSE.

1. The first step is to create the **Index**. On the **Securities** panel, click the **New index** button ![hydra index sec 00](../../../images/hydra-index-sec-00.png).
2. The following window appears: ![hydra index sec](../../../images/hydra-index-sec.png)
3. To create the **Index** instrument, specify a name and add the mathematical formula for a combination of several instruments. Together with the standard mathematical operators, you can use the following functions:
   - **abs(a)** - Returns the absolute value of a number.
   - **acos(a)** - Returns the angle whose cosine is equal to the specified number.
   - **asin(a)** - Returns the angle whose sine is equal to the specified number.
   - **atan(a)** - Returns the angle whose tangent is equal to the specified number.
   - **ceiling(a)** - Returns the smallest integer that is greater than or equal to the specified number.
   - **cos(a)** - Returns the cosine of the specified angle.
   - **exp(a)** - Returns the value of **e** raised to the specified power.
   - **floor(a)** - Returns the largest integer that is less than or equal to the specified number.
   - **log(a)** - Returns the natural logarithm (base **e**) of the specified number.
   - **log10(a)** - Returns the base-10 logarithm of the specified number.
   - **max (a, b)** - Returns the larger of two decimal numbers.
   - **min(a, b)** - Returns the smaller of two decimal numbers.
   - **pow(a, b)** - Returns the specified number raised to the specified power.
   - **sign(a)** - Returns an integer indicating the sign of the specified number.
   - **sin(a)** - Returns the sine of the specified angle.
   - **sqrt (a)** - Returns the square root of the specified number.
   - **tan(a)** - Returns the tangent of the specified angle.
   - **truncate(a)** - Calculates the integer part of the specified number.
4. Enter the mathematical operation that will be used to calculate the index. ![hydra index sec 01](../../../images/hydra-index-sec-01.png)
5. Next, select the [Candles](../working_with_data/view_and_export/candles.md) item in the **Market Data** menu, select the created **Index** instrument and data period, set **Composite Element** in the **Create From:** field, and then click ![hydra find](../../../images/hydra-find.png). ![hydra index candle](../../../images/hydra-index-candle.png)

The generated data can be exported to Excel, XML or TXT formats. Export is done using the drop-down list.

![hydra export](../../../images/hydra-export.png)

## Verify the formula for a single candle

To create a relationship between two spot prices, enter `BTCUSDT@BNB / ETHUSDT@BNB`. After the division sign, start typing the second code and select the required trading venue from the suggestions. Click **Verify**. In case of an error, first verify that both entries exist in the reference list.

![Validated index formula using two instruments](../../../images/hydra-ratio-index.png)

Open both series with the same interval and time zone. Align the rows by the opening time. Divide the closing price of BTCUSDT by the closing price of ETHUSDT for the same interval. If one candle is missing, adjacent rows in order may correspond to different times.
