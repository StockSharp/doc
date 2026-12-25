# Chart

Das Panel **Chart** zeigt die Kerzen jedes Instruments, das im Speicher vorhanden ist. Es wird mit dem Eintrag **Marktdaten → Chart** oder mit der Schaltfläche **Chart** in der Befehlsleiste geöffnet.

In der Zeile über dem Chart werden das **Instrument** und der Zeitraum — Anfangs- und Enddatum — gewählt, danach wird auf **Suchen** geklickt. Die Kerzen werden aus dem Speicher gelesen und während des Lesens gezeichnet; **Stoppen** bricht das Lesen ab, und die Zeile neben den Schaltflächen zeigt, wie die Arbeit vorankommt.

![Hydra-Panel Chart mit Kerzen](../../../images/hydra-chart-pane-00.png)

Darunter befindet sich ein vollwertiges Chart, genau wie im [Terminal](../../terminal/user_interface/components/chart.md): mit Schaltflächenleiste, Kerzenstilen, Indikatoren und Zeichenwerkzeugen. Dem Chart kann ein [Indikator](view_and_export/indicators.md) hinzugefügt werden, und die Schaltfläche **Zeichnen beenden** stoppt das lange Zeichnen eines großen Zeitraums.

## Vergleichen Sie das Diagramm mit der Tabelle

Wählen Sie den gleichen Code, Datum und Intervall wie beim Anzeigen [Kerzen](view_and_export/candles.md). Bewegen Sie den Mauszeiger über eine Kerze und vergleichen Sie die Öffnungszeit, die vier Preise und das Volumen mit einer Zeile in der Tabelle. Wenn die Sortierung der Tabelle geändert wurde, finden Sie die Zeile anhand der Zeit.

![BTCUSDT-Kerzen und Volumen mit gemeinsamer Zeitachse](../../../images/hydra-intraday-chart-volume.png)

Um dem Preis mehr Platz zu geben, ziehen Sie den Trenner zwischen den Bereichen über die kurze Linie in der Mitte. Die Kontrollkästchen in der Legende versteckt eine Serie, aber verändert die Höhe des Bereichs nicht.

## Siehe auch

[Kerzenerzeugung](candles_generation.md)

[Anzeigen und Exportieren](view_and_export.md)
