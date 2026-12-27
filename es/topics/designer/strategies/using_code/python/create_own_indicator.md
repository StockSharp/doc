# Creación de un indicador

## Calcular un máximo móvil en Python

Bajo **Indicadores**, añada un **Python**. En este ejemplo, `RollingTop` almacena los últimos tres precios de cierre. Utilice la misma ventana para encontrar el máximo y para verificar la preparación. En `Reset`, elimine los precios almacenados y reinicie el estado de la clase base.

En las primeras tres cierres 305,22, 305,24 y 305,32, el resultado es 305,32. El máximo puede disminuir incluso en una vela ascendente si el antiguo pico ha salido del intervalo. Cambie la longitud a 4, compile la clase con el mismo nombre y repita la prueba. Asegúrese de que el primer punto generado se haya desplazado a la cuarta vela.

![Métodos de Python para comprobar si el indicador está listo y reiniciarlo](../../../../../images/designer-rolling-top.png)

La creación de un indicador personalizado en la [API](../../../../api.md) se describe en la sección [Indicador personalizado](../../../../api/indicators/custom_indicator.md). Estos indicadores son totalmente compatibles con **Designer**.

Para crear un indicador, debe seleccionar la carpeta **Indicadores** en el panel **Esquemas**, hacer clic con el botón derecho y seleccionar **Añadir** en el menú contextual:

![Designer indicador de código fuente 00](../../../../../images/designer-source-code-indicator-00.png)

El código del indicador tendrá este aspecto:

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
	Indicador de ejemplo que demuestra cómo guardar y cargar parámetros.

	Documentación https://doc.stocksharp.com/topics/designer/strategies/using_code/python/create_own_indicator.html

	Cambia el precio de entrada en +20% o -20%.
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
		"""Determina si el indicador ha recibido suficientes entradas para considerarse formado."""
		return self._isFormed

	def Reset(self):
		"""Restablece el estado del indicador y los contadores internos."""
		super(empty_indicator, self).Reset()
		self._isFormed = False
		self._counter = 0

	def OnProcess(self, input):
		"""
		Procesa el valor de indicador entrante y aplica un cambio aleatorio.

		:param input: Valor de indicador entrante.
		:return: Nuevo DecimalIndicatorValue después de aplicar cambios.
		"""
		# Cada décima llamada intenta devolver un valor vacío
		if random.randint(0, 10) == 0:
			return DecimalIndicatorValue(self, input.Time)

		if self._counter == 5:
			# Por ejemplo, nuestro indicador necesita 5 entradas para quedar formado
			self._isFormed = True
		self._counter += 1

		value = to_decimal(input)

		# Aplicar cambio aleatorio de +/- _change por ciento al valor actual
		value += value * random.randint(-self._change, self._change) / 100.0

		result = DecimalIndicatorValue(self, value, input.Time)
		# Marcar el valor como final según una decisión aleatoria
		result.IsFinal = bool(random.getrandbits(1))
		return result

	def LoadAsync(self, storage, cancellationToken):
		"""
		Carga los parámetros del indicador desde el almacenamiento persistente.

		:param storage: Almacenamiento de configuración desde el que cargar.
		"""
		task = super(empty_indicator, self).LoadAsync(storage, cancellationToken)
		self.Change = storage.GetValue("Change", self.Change)
		return task

	def SaveAsync(self, storage, cancellationToken):
		"""
		Guarda los parámetros del indicador en el almacenamiento persistente.

		:param storage: Almacenamiento de configuración en el que guardar.
		"""
		task = super(empty_indicator, self).SaveAsync(storage, cancellationToken)
		storage.SetValue("Change", self.Change)
		return task

	def __str__(self):
		return f"Cambio: {self.Change}"

	def ToString(self):
		return str(self)
```

Este indicador recibe un valor entrante y realiza una desviación aleatoria basada en el valor especificado del parámetro **Cambio**.

La descripción de los métodos del indicador está disponible en la sección [Indicador personalizado](../../../../api/indicators/custom_indicator.md).

Para añadir el indicador creado al esquema, debe usar el cubo [Indicador](../../using_visual_designer/elements/common/indicator.md) y después establecer en él el indicador deseado:

![Designer indicador de código fuente 01](../../../../../images/designer-source-code-indicator-01.png)

El parámetro **Cambio**, establecido previamente en el código del indicador, se muestra en el panel de propiedades.

> [!WARNING]
> Los indicadores creados con código Python no pueden usarse en estrategias creadas con código Python. Solo pueden usarse en estrategias creadas [a partir de cubos](../../using_visual_designer.md).
