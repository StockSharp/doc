# Hüllkurven

**Hüllkurven** sind ein Indikator, der einen Kanal bildet, der durch Versatz eines gleitenden Durchschnitts um einen bestimmten Wert entsteht. Die Methode zur Konstruktion des Indikators entspricht genau der Konstruktion von Bollinger-Bändern, mit Ausnahme der Berechnung des Abstands, den die Außenlinien vom Durchschnitt haben. Wenn Bollinger-Bänder für diese Berechnung die Standardabweichung verwenden, wird dieser Abstand bei **Hüllkurven** manuell in den Einstellungen festgelegt.
Die eingestellten Parameter sind die Periode des gleitenden Durchschnitts und die Größe der Abweichung.

Um den Indikator zu verwenden, sollte die Klasse [Envelope](xref:StockSharp.Algo.Indicators.Envelope) verwendet werden.

![Hüllkurven Diagramm](../../../../images/indicator-envelope.png)

## Siehe auch

[EMA](ema.md)
