# 在 Visual Studio 和 Visual Studio Code 中调试 DLL

Visual Studio 支持使用调试器附加到正在运行的进程。有关该功能的详细说明，请参阅 Visual Studio 文档[附加到正在运行的进程](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022)。下面使用[使用 DLL](../using_dll.md)章节中添加的策略演示调试过程。

1. 要附加到进程并开始调试 DLL 策略，必须先将该 DLL 加载到内存中。[添加策略](../using_dll.md)后，DLL 会被加载到内存，此时即可附加到进程。

![Designer 创建 DLL 策略 01](../../../../images/designer-creation-strategy-dll-01.png)

2. 在 Visual Studio 中选择 **调试 -> 附加到进程**。

![Designer 使用 Visual Studio 调试 DLL 方块 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. 在 **附加到进程** 对话框的 **可用进程** 列表中，找到需要附加的 **Designer.exe** 进程。

![Designer 使用 Visual Studio 调试 DLL 方块 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

如果该进程由其他用户账户运行，请选中 **显示所有用户的进程** 复选框。

4. 必须确保 **附加到** 字段指定了正确的待调试代码类型。默认的 **自动** 参数会尝试自动判断代码类型，但判断结果并不总是正确。要手动设置代码类型，请执行以下步骤：

- 在 **附加到** 字段中单击 **选择**。
- 在 **选择代码类型** 对话框中选择 **调试这些代码类型**，然后选择需要调试的类型。
- 单击 OK。

![Designer 使用 Visual Studio 调试 DLL 方块 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. 单击 **附加** 按钮。

6. 在 Visual Studio 代码中设置断点。如果 Studio 已进入调试模式，且断点显示为红色实心图标 ![Designer 使用 Visual Studio 调试 DLL 方块 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png)，表示已加载正确版本的 DLL。如果断点显示为红色空心图标 ![Designer 使用 Visual Studio 调试 DLL 方块 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png)，则表示加载了错误版本的 DLL。

7. 本例在 **public void ProcessCandle(Candle candle)** 方法的第一行设置断点。当策略在 [Designer](../../../designer.md) 中运行，并开始向 DLL 传递K线值时，Visual Studio 会在断点处停止。此后即可跟踪代码执行过程：

![Designer 使用 Visual Studio 调试 DLL 方块 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING]
> 代码在调试器中暂停时，**Designer** 内部的所有进程也会暂停。如果程序连接到真实交易环境，长时间停留在断点处可能导致连接中断。

## 从 Visual Studio Code 添加

生成带调试符号的库。打开同一版本的源代码，将配套的 `.pdb` 文件放在 DLL 旁边。在 Designer 中[从库加载策略](../using_dll.md)。在编辑器中选择附加托管调试器的配置，填写正在运行的 Designer 的进程 ID。

1. 在订单簿处理程序内的可执行行上设置断点，并附加到进程。验证调试器是否已加载符号。
2. 运行本地回测。暂停时，检查 `book.Bids[0]` 和 `book.Asks[0]`。在第一个截图示例中，价格分别为 305.23 和 305.25。
3. 按 **F10** 跨过该线，按 **F5** 并比较下一个快照。在断开前移除断点并继续执行。

对于此 Windows 环境下的 `netcoredbg` 配置，路径名中仅允许使用拉丁字母和数字指向调试器可执行文件。如果断点保持未激活状态，请首先检查进程、DLL 路径以及匹配的符号文件。

![断点处的最优买价和卖价](../../../../images/designer-debugger-depth.png)

## 另请参阅

[导出策略](../../export_import/export.md)
