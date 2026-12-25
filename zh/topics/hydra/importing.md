# 导入

[Hydra](../hydra.md) 可以导入以 .csv 格式保存的自有数据。要执行导入，请打开 **导入** 菜单，然后选择要导入的交易所数据类型。

![导入 截图](../../images/hydra-import-menu.png)

可以导入以下数据类型：

- [K线](importing/candles.md)
- [交易品种](importing/instruments.md)
- [逐笔成交](importing/ticks.md)
- [订单簿](importing/order_books.md)
- [订单日志](importing/order_log.md)
- [Level 1](importing/level_1.md)
- [新闻](importing/news.md)
- [自有交易事务](importing/transactions.md)

**观看[视频教程](videos/import_task.md)**

## 导入前需要检查的内容

以文本形式打开源文件。如果一行包含四个字段分隔符，预期有五个列。在教程文件中，字段以分号分隔，数字的小数部分以点分隔。这些是不同的设置。

![分隔符、跳过表头和前两个品种字段](../../images/hydra-csv-map.png)

对于带有头部和两个记录的文件，跳过第一行。按照文件中的字段顺序进行匹配，并点击 **预览**。表格中应包含两行。如果出现三行，请检查参考文件中是否包含了表头。没有解析错误并不保证字段匹配正确。
