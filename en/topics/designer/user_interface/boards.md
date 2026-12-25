# Boards

In the **Board editor** panel, you can create **Boards** and **Exchanges**, and view or customize existing ones.

![Designer Boards](../../../images/designer-boards.png)

In [S#](../../api.md), instruments from different sources use a unified identifier consisting of the instrument code and the board code. The syntax is [**instrument code**]@[board code]. For example, for **AAPL** shares of the **NASDAQ** exchange, the identifier is **AAPL@NASDAQ**. Each instrument is attached to a specific board on which it is traded. However, the instrument can be traded on different boards. In this case, the board codes will be different. For each board, you can set up a work schedule with working days and weekends.

The exchange may have several boards with different terms of trade (session time, commission, etc.). But each board is attached to a specific exchange. Therefore, in the **Board editor**, when you select a board, the information about the exchange will automatically change to the exchange on which the board is located. For each exchange, you can set the exchange's code, country, Russian-language and English-language names.

## A regular day, an exception, and the last day of the period

On the training venue, enable the schedule and specify the time zone. For the period up to and including December 31, set the general hours and separate Monday hours. Mark December 25 as a non-trading day, and set a session on December 31 from 10:00:00 to 13:59:59.

Save the trading venue and reopen it. On December 25, intervals should be absent. On December 31, check two adjacent moments. The session is still running at 13:59:59 and has already ended at 14:00:00. Verify the time in the trading venue's time zone.

![Session schedule with a separate Monday interval](../../../images/designer-session-calendar.png)
