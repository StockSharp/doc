# インジケーターの作成

## Pythonでローリング最大値を計算する

**インジケーター** に **Python** インジケーターを追加します。この例では、`RollingTop` が過去3日の終値を保存します。最大値を求めるためにも、準備状態を確認するために同じウィンドウを使用します。`Reset` では、保存された価格をクリアし、ベースクラスの状態をリセットします。

最初の3つの閉じ値である305.22、305.24、および305.32において、結果は305.32になります。上昇するローソク足の場合でも、古いピークがウィンドウから退出した場合、最大値は減少することがあります。長さを4に変更し、同じ名前のクラスをコンパイルしてテストを繰り返してください。その結果、最初に生成されたポイントが第4のローソク足に移動していることを確認してください。

![Python で指標の準備状態を判定し初期化するメソッド](../../../../../images/designer-rolling-top.png)

[API](../../../../api.md) でカスタムインジケーターを作成する方法は、[カスタムインジケーター](../../../../api/indicators/custom_indicator.md)セクションで説明されています。このようなインジケーターは **Designer** と完全に互換性があります。

インジケーターを作成するには、**スキーム** パネルで **インジケーター** フォルダーを選択し、右クリックしてコンテキストメニューから **追加** を選択する必要があります。

![Designer ソースコードインジケーター 00](../../../../../images/designer-source-code-indicator-00.png)

インジケーターコードは次のようになります。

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
	パラメーターの保存と読み込みを示すサンプルインジケーター。

	ドキュメント https://doc.stocksharp.com/topics/designer/strategies/using_code/python/create_own_indicator.html

	入力価格を +20% または -20% 変化させます。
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
		"""インジケーターが形成済みと見なされるだけの十分な入力を受け取ったかどうかを判定します。"""
		return self._isFormed

	def Reset(self):
		"""インジケーターの状態と内部カウンターをリセットします。"""
		super(empty_indicator, self).Reset()
		self._isFormed = False
		self._counter = 0

	def OnProcess(self, input):
		"""
		入力されたインジケーター値を処理し、ランダムな変化を適用します。

		:param input: 入力されたインジケーター値。
		:return: 変更適用後の新しい DecimalIndicatorValue。
		"""
		# 10 回に 1 回、空の値を返そうとする
		if random.randint(0, 10) == 0:
			return DecimalIndicatorValue(self, input.Time)

		if self._counter == 5:
			# 例として、このインジケーターは形成済みになるために 5 個の入力を必要とする
			self._isFormed = True
		self._counter += 1

		value = to_decimal(input)

		# 現在値に +/- _change パーセントのランダムな変化を適用する
		value += value * random.randint(-self._change, self._change) / 100.0

		result = DecimalIndicatorValue(self, value, input.Time)
		# ランダムな判定に基づいて値を最終値としてマークする
		result.IsFinal = bool(random.getrandbits(1))
		return result

	def LoadAsync(self, storage, cancellationToken):
		"""
		永続ストレージからインジケーターパラメーターを読み込みます。

		:param storage: 読み込み元の設定ストレージ。
		"""
		task = super(empty_indicator, self).LoadAsync(storage, cancellationToken)
		self.Change = storage.GetValue("Change", self.Change)
		return task

	def SaveAsync(self, storage, cancellationToken):
		"""
		インジケーターパラメーターを永続ストレージへ保存します。

		:param storage: 保存先の設定ストレージ。
		"""
		task = super(empty_indicator, self).SaveAsync(storage, cancellationToken)
		storage.SetValue("Change", self.Change)
		return task

	def __str__(self):
		return f"変化: {self.Change}"

	def ToString(self):
		return str(self)
```

このインジケーターは入力値を受け取り、指定された **変更** パラメーター値に基づいてランダムな偏差を加えます。

インジケーターメソッドの説明は、[カスタムインジケーター](../../../../api/indicators/custom_indicator.md)セクションで確認できます。

作成したインジケーターをスキームに追加するには、[インジケーター](../../using_visual_designer/elements/common/indicator.md) キューブを使用し、その内部で目的のインジケーターを設定する必要があります。

![Designer ソースコードインジケーター 01](../../../../../images/designer-source-code-indicator-01.png)

インジケーターコードで事前に設定した **変更** パラメーターが、プロパティパネルに表示されます。

> [!WARNING]
> Python コードのインジケーターは、Python コードで作成されたストラテジーでは使用できません。[キューブから](../../using_visual_designer.md)作成されたストラテジーでのみ使用できます。
