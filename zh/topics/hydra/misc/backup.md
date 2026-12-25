# 备份

[S#](../../api.md) 提供将已下载数据备份到 [Amazon Web Services (AWS)](https://aws.amazon.com/s3/) 云存储的功能。

要使用备份功能，需要先创建并配置 AWS 账户，然后创建和配置“备份任务”。

## 备份时应包含的内容

明确需要恢复的内容。要传输两天的K线数据，需保留从根数据文件夹开始到每个日期对应文件夹的目录结构。不同日期的同名文件不得合并到同一个目录中。需记录每个文件的交易品种、时间间隔、格式、大小和校验和。

市场数据副本不会自动传递源设置和工作区配置。在替换工作区文件之前，请检查它们[在单独文件夹中](backup/recovery.md)。

## 推荐内容

[设置](backup/setup.md)

[Hydra 设置](backup/hydra_settings.md)

[恢复](backup/recovery.md)
