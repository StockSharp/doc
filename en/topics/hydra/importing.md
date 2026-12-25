# Importing

[Hydra](../hydra.md) allows you to import your own data saved in the .csv format. To import, open the **Import** menu, and select the type of exchange data that you want to import.

![hydra import menu](../../images/hydra-import-menu.png)

The following types can be imported: 

- [Candles](importing/candles.md)
- [Securities](importing/instruments.md)
- [Trades](importing/ticks.md)
- [Order books](importing/order_books.md)
- [Order log](importing/order_log.md)
- [Level 1](importing/level_1.md)
- [News](importing/news.md)
- [Own transactions](importing/transactions.md)

**Watch [video tutorial](videos/import_task.md)**

## What to check before import

Open the source file as text. If a line contains four field delimiters, expect five columns. In the tutorial file, fields are separated by a semicolon, and the fractional part of a number is separated by a point. These are different settings.

![Delimiter, skipped header and first two instrument fields](../../images/hydra-csv-map.png)

For a file with a header and two records, skip the first row. Match the fields in file order and click **Preview**. The table should contain two rows. If there are three rows, check whether the headers have been included in the reference. The absence of parsing errors does not guarantee correct field matching.
