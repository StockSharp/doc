# Synchronization

Menu **Import \=\> Synchronize**.

![hydra sync](../../../images/hydra-sync.png)

It allows you to recover the instruments from downloaded files.

The **Import \=\> Build index** item rebuilds the storage index — the list of which data for which days it contains. Hydra also rebuilds the index by itself, at the interval set in the general settings.

## What to choose after moving files

If a symbol search returns no instrument, start with **Synchronize**. If the instrument already exists but a saved day is missing from the calendar, check which storage location and data format are selected. Then choose **Build index**. Open a day with known data and compare it with the original copy. Rebuilding the index does not download missing candles from the exchange.
