# Instruments mapping

See the [Matching instruments-connections](../instruments_and_boards/matching_instruments_connections.md) section.

## Send the client a different venue code

In the **Securities and connections** panel, select **Hydra as server**. The first two columns define the code and trading venue for the client. The two columns on the right specify the instrument and trading venue in the adapter. Even if the instrument code is the same, fill out both pairs of fields.

![Client symbol BTCUSDT@DEMO mapped to BTCUSDT@BNB in the adapter](../../../images/hydra-server-symbol-map.png)

Preserve the correspondence. From the client request the reference data, then the data for a known day by code `BTCUSDT@DEMO`. Compare the candles with the original series `BTCUSDT@BNB`. For control, request an instrument not added to the table. Its trading venue should remain unchanged.
