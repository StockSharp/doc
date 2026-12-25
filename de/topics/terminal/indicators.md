# Indikatoren

Terminal verwendet den StockSharp-Indikatorkatalog für die technische Analyse. Der Katalog verlinkt die einzelnen Indikatoren und erklärt, was sie berechnen.

Siehe [Liste der Indikatoren](../api/indicators/list_of_indicators.md)

## Das Indikator auf dem Preis überlagern oder einen separaten Bereich verwenden

Für einen gleitenden Durchschnitt wählen Sie den Bereich der Kerze auf [dem Diagramm](user_interface/components/chart.md) aus und fügen einen Indikator über **ƒx** hinzu. Wählen Sie die Serie aus, auf der die Linie berechnet wird. Für den RSI fügen Sie einen Preisebereich unter dem Preis hinzu und rufen dann den Indikator speziell innerhalb dieses Bereichs auf. Stellen Sie sicher, dass der RSI nun seine eigene Skala hat.

Beim Umgang mit mehreren Serien prüfen Sie das Instrument, den Zeitraum und die Quelle. Eine Linie basierend auf Kerzen mit einer Dauer von fünf Minuten und einer Einstellung von 20 Perioden sowie eine Linie mit dem gleichen Zeitraum basierend auf Kerzen mit einer Dauer von fünfzehn Minuten umfasst unterschiedliche historische Dauer.
