# 创建指标

## 用 Python 计算滚动最大值

在**指标**下，添加一个**Python**指标。在此示例中，`RollingTop` 存储最近三个收盘价。使用相同的窗口来查找最大值并检查准备状态。在 `Reset` 中，清除存储的价格并重置基类状态。

在前三个闭合价格305.22、305.24和305.32中，结果为305.32。即使K线上涨，最大值也可能因旧高点已退出窗口而下降。将长度更改为4，使用相同名称编译该类并重复测试。确保第一个生成的点已移动到第四根K线。

![用 Python 检查指标就绪状态并重置指标的方法](../../../../../images/designer-rolling-top.png)

有关在 [API](../../../../api.md) 中创建自定义指标的方法，请参阅[自定义指标](../../../../api/indicators/custom_indicator.md)。此类指标与 **Designer** 完全兼容。

要创建指标，请在 **策略图** 面板中选择 **指标** 文件夹，右键单击该文件夹，然后在上下文菜单中选择 **添加**：

![Designer 源代码指标 00](../../../../../images/designer-source-code-indicator-00.png)

指标代码如下：

```python
import clr
import random

clr.AddReference("Ecng.Serialization")
clr.AddReference("StockSharp.BusinessEntities")
clr.AddReference("StockSharp.Algo")
clr.AddReference("StockSharp.Algo.Indicators")

from Ecng.Serialization import SettingsStorageExtensions
from StockSharp.Algo.Indicators import BaseIndicator, DecimalIndicatorValue
from indicator_extensions import *

clr.ImportExtensions(SettingsStorageExtensions)

class empty_indicator(BaseIndicator):
	"""
	演示保存和加载参数的示例指标。

	文档 https://doc.stocksharp.com/topics/designer/strategies/using_code/python/create_own_indicator.html

	将输入价格调整 +20% 或 -20%。
	"""
	def __init__(self):
		super(empty_indicator, self).__init__()
		self._change = 20
		self._counter = 0
		self._isFormed = False

	@property
	def Change(self) -> int:
		return self._change

	@Change.setter
	def Change(self, value):
		self._change = value
		self.Reset()

	def CalcIsFormed(self):
		"""判断指标是否已收到足够的输入并可视为已形成。"""
		return self._isFormed

	def Reset(self):
		"""重置指标状态和内部计数器。"""
		super(empty_indicator, self).Reset()
		self._isFormed = False
		self._counter = 0

	def OnProcess(self, input):
		"""
		处理传入的指标值并应用随机变化。

		:param input: 传入的指标值。
		:return: 应用变化后的新 DecimalIndicatorValue。
		"""
		# 每第 10 次调用尝试返回空值
		if random.randint(0, 10) == 0:
			return DecimalIndicatorValue(self, input.Time)

		if self._counter == 5:
			# 例如，此指标需要 5 个输入值才会形成
			self._isFormed = True
		self._counter += 1

		value = to_decimal(input)

		# 对当前值应用 +/- _change 百分比的随机变化
		value += value * random.randint(-self._change, self._change) / 100.0

		result = DecimalIndicatorValue(self, value, input.Time)
		# 根据随机决策将值标记为最终值
		result.IsFinal = bool(random.getrandbits(1))
		return result

	def LoadAsync(self, storage, cancellationToken):
		"""
		从持久化存储加载指标参数。

		:param storage: 要从中加载的设置存储。
		"""
		task = super(empty_indicator, self).LoadAsync(storage, cancellationToken)
		self.Change = storage.GetValue("Change", self.Change)
		return task

	def SaveAsync(self, storage, cancellationToken):
		"""
		将指标参数保存到持久化存储。

		:param storage: 要保存到的设置存储。
		"""
		task = super(empty_indicator, self).SaveAsync(storage, cancellationToken)
		storage.SetValue("Change", self.Change)
		return task

	def __str__(self):
		return f"变化: {self.Change}"

	def ToString(self):
		return str(self)
```

该指标接收输入值，并根据 **变化** 参数对该值进行随机偏移。

有关指标方法的说明，请参阅[自定义指标](../../../../api/indicators/custom_indicator.md)。

要将创建的指标添加到策略图，请使用 [指标](../../using_visual_designer/elements/common/indicator.md) 模块，并在其中选择所需指标：

![Designer 源代码指标 01](../../../../../images/designer-source-code-indicator-01.png)

属性面板会显示此前在指标代码中定义的 **变化** 参数。

> [!WARNING]
> 使用 Python 代码创建的指标不能用于同样使用 Python 代码创建的策略，只能用于通过[模块](../../using_visual_designer.md)创建的策略。
