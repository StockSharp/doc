# Tick-Trades

Die Komponente **Ausführungs-Feed** zeigt die einzelnen Trades an, die über die Abonnements der Strategie eingehen. Die Strategie legt fest, für welche Instrumente Trades abonniert werden.

![Designer Tick-Ausführungen](../../../../images/designer-tape-trades.png)

## Wie man einen eigenen Handel von einem Markthandel abgrenzt

Vergleichen Sie das **Trades-Feed** mit der **Ausführungen**-Tabelle. Im ersten Fall suchen Sie nach Marktevents nach Instrument. Im zweiten Fall finden Sie Strategie-Ausführungen und deren Zuordnung zu Ordernummern. Um die Feeds zu überprüfen, stellen Sie sicher, dass die Strategie abonniert ist, um Ticks zu erhalten. Eine Abonnement des Orderbuchs liefert Updates zu Änderungen im Preisniveau, jedoch füllt es allein das Tick-Feed nicht aus.

![Eigene Ausführung mit Ordernummer](../../../../images/designer-own-execution.png)
