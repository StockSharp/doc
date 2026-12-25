# Kontinuierliche Futures

In **Marktdaten** erstellen Sie ein kontinuierliches Instrument. Auf der **Ablauf**-Registerkarte fügen Sie Verträge nacheinander hinzu und legen die Rollover-Zeit für jeden der Verträge fest. Überprüfen Sie die Zeitzone des Handelsplatzes.

Bei einer Grenze am 25. September 2026 um 08:00:00 UTC gehört die um 08:00 beginnende Kerze zum Septemberkontrakt. Ab 08:05 gilt der Dezemberkontrakt. Verschieben Sie die Grenze auf 07:59:59, gehört bereits die Kerze von 08:00 zum Dezemberkontrakt. Vergleichen Sie den Preis mit der Kerze des ursprünglichen Kontrakts. Eine Kurslücke an der Grenze kann durch den Kontraktwechsel entstehen.

Siehe auch [Kontinuierliche Futures in Hydra](../../hydra/instruments_and_boards/continuous_futures.md).

![Zwei Terminkontrakte in der Reihenfolge des Kontraktwechsels](../../../images/designer-rollover-chain.png)
