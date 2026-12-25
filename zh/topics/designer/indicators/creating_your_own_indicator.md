# 创建自定义指标

**Designer** 提供两种创建自定义指标的方式：

- 通过 [代码](../strategies/using_code/csharp/create_own_indicator.md)
- 通过[导入 DLL](../strategies/using_dll/create_element_and_indicator.md)

## 找到新的指标

选择在 [C#](../strategies/using_code/csharp/create_own_indicator.md)、[F#](../strategies/using_code/fsharp/create_own_indicator.md)、[Python](../strategies/using_code/python/create_own_indicator.md) 或 [从库中](../strategies/using_dll/create_element_and_indicator.md) 中的实现。编译成功后，打开流程图，添加标准模块 **指标**，并在类型列表中找到你的类。验证第一组完整数据序列的值，然后重新开始计算。为了验证重置，原始周期和数据必须保持不变。
