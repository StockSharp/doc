# 配置文件和手动数据恢复

## 文件存储在哪里？

Avalonia 版本通常将配置文件存储在 **文档 → StockSharp → DesignerAvalonia** 中。WPF 版本使用 **文档 → StockSharp → Designer**。如果 Avalonia 文件夹不存在，程序在启动时可能会从现有的 WPF 配置文件中迁移数据。程序和配置文件位于不同的目录中。对于 [更新](../update_to_the_new_version.md)，请使用安装程序。

| 文件或文件夹 | 目的 |
|---|---|
| `Backtest`, `Live`, `Remote`, `Optimization` | 回测、实时交易、远程运行和优化的配置 |
| `Custom`, `Indicator` | 自定义元素和指标 |
| `settings.json` | 布局、应用程序设置和连接 |
| `platform_config.json`, `logManager.json` | 平台设置和日志记录 |
| `Logs` | 将日志文件写入此文件夹时的日志文件 |
| `exchange.csv`, `exchangeboard.csv`, `security.csv` | 交易所、交易场所和交易品种 |
| `portfolio.csv`, `position.csv` | 使用这些文件时的组合和持仓数据 |
| `Storage` | 本地历史记录，如果这是所选的存储目录 |

## 恢复一个配置

要更正标签，只需编辑[表中的描述](../user_interface/schemas.md)即可。如果卡片本身已损坏，则需要保存的副本。

1. 停止计算，断开交易连接，并关闭 Designer。将当前整个配置文件安全地保存到指定位置。如果历史数据单独存储，请记录其路径。
2. 将 `Backtest` 文件与其备份副本进行比较。验证外部 `Id`、`Description` 和流程图名称。嵌套组合的标识符和配置标识符具有不同的用途。
3. 检查差异。当替换整个文件时，之前的参数、连接和源代码将被恢复。如果需要以当前形式保留，应分别保存两个版本。
4. 仅恢复所需的文件并保留其原始名称。启动后，验证策略的名称和属性、相邻行以及历史数据的可用性。

![配置文件中的方案名称和组合标识符](../../../images/designer-configuration-identity.png)

在试用版本中，描述指定的成交量为25，而实际变量值为1。在从归档中恢复一张卡片后，两个值才匹配。在此过程中，工作区设置未被替换。要将策略传递给其他人，请使用[导出](../export_import/export.md)。不要与包含连接数据的配置文件共享。
