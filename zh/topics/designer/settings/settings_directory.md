# 设置目录

使用 [Designer](../../designer.md) 时，需要注意以下目录：

1. [Designer](../../designer.md) 的安装目录。可以在此目录中运行 **Designer.exe** 启动 [Designer](../../designer.md)，也可以运行 **Designer.Update.exe** 更新 [Designer](../../designer.md)。删除此目录会删除 [Designer](../../designer.md) 程序，但不会删除 [Designer](../../designer.md) 设置。

2. **Designer** 将设置和策略保存在用户的“文档”文件夹中。Avalonia 版使用 `StockSharp/DesignerAvalonia`，WPF 版使用 `StockSharp/Designer`。如果 Avalonia 文件夹不存在，Designer 会创建该文件夹，并在 WPF 文件夹存在时复制其中的设置和数据。删除 Avalonia 文件夹会删除其中保存的数据。下次启动时，Designer 可以再次导入 WPF 数据。

该目录包含以下文件夹和文件：

- `Backtest`、`Live`、`Remote`、`Optimization`、`Custom` 和 `Indicator` 文件夹分别对应[策略图面板](../user_interface/schemas.md)中的 **回测**、**实时**、**远程**、优化、**自己的元素** 和 **指标** 文件夹。每个策略、模块或指标都单独保存为一个 JSON 文件，文件名使用标识符而不是名称。删除文件会从[策略图面板](../user_interface/schemas.md)中删除对应的策略或模块。请勿手动编辑这些文件，否则可能导致对应的策略或模块损坏。启动时会跳过无法读取的文件：其余策略照常加载，原因会写入日志。如果手动将策略文件添加到这些文件夹之一并重新启动 [Designer](../../designer.md)，该策略会显示在[策略图面板](../user_interface/schemas.md)的相应文件夹中。
- **Logs** 包含 [Designer](../../designer.md) 的全部崩溃日志，可简化 [Designer](../../designer.md) 故障排查。
- `Storage` 包含 [Designer](../../designer.md) 下载到相应[市场数据存储](../market_data_storage.md)的市场数据。创建[市场数据存储](../market_data_storage.md)时会创建该文件夹，默认路径也指向此文件夹。删除此文件夹会删除对应存储中的全部已下载市场数据。如果存储中包含 CSV 文件，可以使用标准文本编辑器或 MS Excel 编辑；BIN 文件不能手动编辑。
- **exchange.csv** 和 **exchangeboard.csv** 包含**交易所**列表、交易品种代码和交易模式。这些文件可以使用标准文本编辑器或 MS Excel 编辑。
- **security.csv** 包含所有来源接收和创建的全部交易品种。删除此文件会删除 [Designer](../../designer.md) 中的所有交易品种。添加新交易品种的方法请参阅[下载交易品种](../market_data_storage/download_instruments.md)和[创建交易品种](../market_data_storage/create_instrument.md)。该文件可以使用标准文本编辑器或 MS Excel 编辑。
- **portfolio.csv** 和 **position.csv** 包含所有接收和创建的投资组合及其当前持仓。删除这些文件会删除 [Designer](../../designer.md) 中对应的全部数据。如果 [Designer](../../designer.md) 在每次连接时都会重新接收投资组合信息，持仓信息仍可能永久丢失。这些文件可以使用标准文本编辑器或 MS Excel 编辑。
- **settings.json** 包含当前设置。[Designer](../../designer.md) 会在设置更改或程序关闭时创建此文件。删除此文件会将当前设置恢复为默认值。请勿手动编辑此文件，否则可能导致 [Designer](../../designer.md) 损坏。

在手动编辑单个文件或重置 [Designer](../../designer.md) 设置之前，请先备份要修改的文件或整个目录。

## 推荐内容

[更新到新版本](../update_to_the_new_version.md)
