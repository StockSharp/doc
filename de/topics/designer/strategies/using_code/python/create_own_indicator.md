# Indikator erstellen

## Berechnen Sie ein rutschendes Maximum in Python

Unter **Indikatoren**, fügen Sie einen **Python**-Indikator hinzu. In diesem Beispiel speichert `RollingTop` die letzten drei Schlusskurse. Verwenden Sie das gleiche Fenster, um das Maximum zu bestimmen und die Bereitschaft zu überprüfen. In `Reset` werden die gespeicherten Preise gelöscht und der Zustand der Basisklasse zurückgesetzt.

Bei den ersten drei Schließungen 305,22, 305,24 und 305,32 ergibt sich der Wert 305,32. Das Maximum kann sogar bei einem steigenden Kerzenabschnitt abnehmen, wenn der alte Höchstwert aus dem Fenster geraten ist. Ändern Sie die Länge auf 4, kompilieren Sie die Klasse unter dem gleichen Namen und wiederholen Sie den Test. Stellen Sie sicher, dass der erstmals erzeugte Punkt auf die vierte Kerze verschoben wurde.

![Python-Methoden für Bereitschaftsprüfung und Zurücksetzen des Indikators](../../../../../images/designer-rolling-top.png)

Das Erstellen eines eigenen Indikators in der [API](../../../../api.md) wird im Abschnitt [Benutzerdefinierter Indikator](../../../../api/indicators/custom_indicator.md) beschrieben. Solche Indikatoren sind vollständig mit **Designer** kompatibel.

Um einen Indikator zu erstellen, wählen Sie im Panel **Schemata** den Ordner **Indikatoren** aus, klicken mit der rechten Maustaste und wählen im Kontextmenü **Hinzufügen**:

![Designer Quellcode-Indikator 00](../../../../../images/designer-source-code-indicator-00.png)

Der Indikatorcode sieht folgendermaßen aus:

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
	Beispielindikator zum Speichern und Laden von Parametern.

	Dokumentation https://doc.stocksharp.com/topics/designer/strategies/using_code/python/create_own_indicator.html

	Ändert den Eingangspreis um +20 % oder -20 %.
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
		"""Bestimmt, ob der Indikator genug Eingaben erhalten hat, um als gebildet zu gelten."""
		return self._isFormed

	def Reset(self):
		"""Setzt den Zustand des Indikators und interne Zähler zurück."""
		super(empty_indicator, self).Reset()
		self._isFormed = False
		self._counter = 0

	def OnProcess(self, input):
		"""
		Verarbeitet den eingehenden Indikatorwert und wendet eine zufällige Änderung an.

		:param input: Der eingehende Indikatorwert.
		:return: Ein neuer DecimalIndicatorValue nach Anwendung der Änderungen.
		"""
		# Bei jedem 10. Aufruf versuchen, einen leeren Wert zurückzugeben
		if random.randint(0, 10) == 0:
			return DecimalIndicatorValue(self, input.Time)

		if self._counter == 5:
			# Zum Beispiel benötigt unser Indikator 5 Eingaben, um gebildet zu werden
			self._isFormed = True
		self._counter += 1

		value = to_decimal(input)

		# Zufällige Änderung um +/- _change Prozent auf den aktuellen Wert anwenden
		value += value * random.randint(-self._change, self._change) / 100.0

		result = DecimalIndicatorValue(self, value, input.Time)
		# Wert auf Basis einer zufälligen Entscheidung als final markieren
		result.IsFinal = bool(random.getrandbits(1))
		return result

	def LoadAsync(self, storage, cancellationToken):
		"""
		Lädt die Indikatorparameter aus dem persistenten Speicher.

		:param storage: Der Einstellungsspeicher, aus dem geladen wird.
		"""
		task = super(empty_indicator, self).LoadAsync(storage, cancellationToken)
		self.Change = storage.GetValue("Change", self.Change)
		return task

	def SaveAsync(self, storage, cancellationToken):
		"""
		Speichert die Indikatorparameter im persistenten Speicher.

		:param storage: Der Einstellungsspeicher, in den gespeichert wird.
		"""
		task = super(empty_indicator, self).SaveAsync(storage, cancellationToken)
		storage.SetValue("Change", self.Change)
		return task

	def __str__(self):
		return f"Änderung: {self.Change}"

	def ToString(self):
		return str(self)
```

Dieser Indikator empfängt einen eingehenden Wert und erzeugt auf Basis des angegebenen Parameterwerts **Änderung** eine zufällige Abweichung.

Die Beschreibung der Indikatormethoden finden Sie im Abschnitt [Benutzerdefinierter Indikator](../../../../api/indicators/custom_indicator.md).

Um den erstellten Indikator zum Schema hinzuzufügen, verwenden Sie den Würfel [Indikator](../../using_visual_designer/elements/common/indicator.md) und legen darin den gewünschten Indikator fest:

![Designer Quellcode-Indikator 01](../../../../../images/designer-source-code-indicator-01.png)

Der Parameter **Änderung**, der zuvor im Indikatorcode festgelegt wurde, wird im Eigenschaftenpanel angezeigt.

> [!WARNING]
> Indikatoren aus Python-Code können nicht in Strategien verwendet werden, die in Python-Code erstellt wurden. Sie können nur in Strategien verwendet werden, die [aus Würfeln](../../using_visual_designer.md) erstellt wurden.
