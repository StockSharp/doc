# Chart

Öffnen Sie **Marktdaten → Chart**. Wählen Sie den gewünschten Wert sowie Anfangs- und Enddatum aus. Stellen Sie links in der vertikalen Werkzeugleiste ein Zeitintervall ein, für das Kerzen gespeichert sind. Klicken Sie auf **Suchen**. Mit **Stoppen** brechen Sie den Ladevorgang ab.

![Fünf-Minuten-Kerzen für BTCUSDT auf Binance am 18. Dezember 2026](../../../images/hydra-chart-pane-00.png)

## Kurs und Volumen

Ziehen Sie den kurzen Griff in der Mitte der Trennlinie nach unten, um dem Kurs mehr Platz zu geben. Mit dem Kontrollkästchen neben dem Namen einer Reihe in der Legende blenden Sie die Reihe ein oder aus. Die Höhe des Bereichs bleibt dabei erhalten.

![Kurs und Volumen nach der Größenänderung mit gemeinsamer Zeitachse](../../../images/hydra-intraday-chart-volume.png)

Wählen Sie zum Abgleich in der [Tabelle](view_and_export/candles.md) dasselbe Instrument, Datum und Zeitintervall aus. Zeigen Sie auf eine Kerze und suchen Sie die Zeile mit der entsprechenden Eröffnungszeit. Vergleichen Sie Eröffnungs-, Höchst-, Tiefst- und Schlusskurs sowie das Volumen.

## ADX hinzufügen

1. Klicken Sie in der linken Werkzeugleiste auf **ƒx** und wählen Sie **Panel hinzufügen**. Unter dem Volumen entsteht ein Bereich mit eigener Skala.
2. Klicken Sie mit der rechten Maustaste in den neuen Bereich und wählen Sie **Indikator…**.
3. Suchen Sie nach **ADX**, wählen Sie den Treffer und belassen Sie den **Zeitraum** bei 14. Bei einer einzigen Reihe lassen Sie die automatische Auswahl der Kerzen aktiviert. Bei mehreren Reihen deaktivieren Sie die Option und wählen nach dem Klick auf **OK** die gewünschten Kerzen aus.

![ADX mit der Periode 14 und automatischer Kerzenauswahl](../../../images/hydra-chart-adx-picker.png)

Hydra berechnet den [ADX](../../api/indicators/list_of_indicators/adx.md) aus den gewählten Kerzen. Im unteren Bereich sehen Sie drei Linien. Der ADX misst die Trendstärke. Mit DI+ und DI− vergleichen Sie die Aufwärts- und Abwärtsbewegung. Ziehen Sie die Trennlinie über dem Indikator nach oben, um die Linien genauer zu betrachten.

![BTCUSDT-Kerzen, Volumen und die Linien ADX, DI+ und DI− auf derselben Zeitachse](../../../images/hydra-chart-adx.png)

Zum [Berechnen und Exportieren der Werte](view_and_export/indicators.md) öffnen Sie die separate Indikatortabelle. Die Zeichenwerkzeuge sind im Abschnitt [Chart im Terminal](../../terminal/user_interface/components/chart.md) beschrieben.

## Siehe auch

[Kerzenerzeugung](candles_generation.md)

[Anzeigen und Exportieren](view_and_export.md)
