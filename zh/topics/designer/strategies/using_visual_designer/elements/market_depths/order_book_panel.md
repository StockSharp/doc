# 订单簿面板

![Designer 订单簿面板](../../../../../../images/designer-order-book-panel.png)

该模块用于在专用图形组件 [订单簿](../../../../user_interface/components/order_book.md) 中显示市场深度。

[订单簿](../../../../user_interface/components/order_book.md) 组件需要从 **回测** 或 **交易** 选项卡的 [组件](../../../../user_interface/components.md) 组中添加。有关 [订单簿](../../../../user_interface/components/order_book.md) 组件的详细信息，请参阅 [订单簿](../../../../user_interface/components/order_book.md) 章节。

### 输入端口

- **订单簿** - 要显示的市场深度。
- **订单** - 其数量需要显示在 *自有数量* 列中的订单。
- **订单错误** - 注册或撤销订单时发生的错误，需要为其显示动画。

## 为什么表格是空的？

依次检查输出[订单簿](order_book.md)、与面板的连接以及图形组件所选的数据源。如果打开了多个策略，需确保表格属于正确的文档。测试完成后，切换到相邻选项卡再返回。最后获取的快照应保持可见。

## 另请参阅

[分组订单簿](grouped_order_book.md)
