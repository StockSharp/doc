# Protokolle

Die Registerkarte **Protokolle** zeigt alles, was die Anwendung über ihre Arbeit meldet: Meldungen der Verbindung, der Strategien, der Emulation und der Shell selbst.

![Registerkarte mit den Protokolleinträgen von Shell](../../../images/shell-log-00.png)

Jeder Eintrag besteht aus Zeit, Stufe (Debug, Information, Warnung, Fehler), Quelle und Text. Einträge von Strategien sind mit der Kennung der Strategie markiert, deshalb ist bei mehreren gleichzeitig laufenden Strategien zu sehen, von wem eine Meldung stammt.

Über der Tabelle wird angezeigt, wie viele Fehler und Warnungen sich angesammelt haben, dazu eine Schaltfläche, die das Protokoll leert. Die Tabelle selbst kann Einträge nach Stufe filtern, nach Text suchen, Spalten auswählen und ihren Inhalt exportieren.

Die Protokolle sind die erste Stelle, an der Sie nachsehen sollten, wenn eine Strategie nicht startet, keine Orders platziert oder ein Durchlauf auf historischen Daten direkt nach dem Beginn endet.

## Wie man den Grund für einen verpassten Umkehrpunkt findet

Öffnen Sie das Log nach [dem Test mit Volumenbegrenzung](emulation.md). In der Tabelle der Orders wird der Status als **Fehler** angezeigt, während der Fehlerzähler im Log null ist. Der Risikoregelnachricht wird als Warnung protokolliert.

1. Erweitern Sie **Allgemein → Strategien** und wählen Sie den gewünschten Roboter aus. Finden Sie die erste Warnung. In den benachbarten Nachrichten können Sie sehen, wann der Handel blockiert ist und wann die Beschränkung aufgehoben wird.

![Strategiemeldungen beim Auslösen der Risikoregel](../../../images/shell-risk-log-00.png)

2. Im Suchfeld geben Sie `StopTrading` ein. Wenn die Zeilen verschwinden, prüfen Sie, ob **Warnungen** aktiviert sind. Die Suche berücksichtigt die ausgewählten Ebenen und Quelle.

![Warnungen nach Aktionsname filtern](../../../images/shell-log-search-00.png)

3. Zurück zur Quelle **Allgemein** gehen, **Nachrichten** aktivieren und die Abfrage mit `Started` ersetzen. Finden Sie die Quelle und die Zeit des Wechsels in den Betriebszustand. Der gleiche Text erscheint beim Verlassen dieses Zustands. Beide Teile der Zeile mit dem Pfeil lesen.

![Statuswechsel des Simulators im Protokoll suchen](../../../images/shell-log-start-00.png)

Die Suchleiste vor dem nächsten Start löschen. Wenn Sie neue Nachrichten beim Eintreffen sehen möchten, aktivieren Sie **Automatisches Scrollen**.

Öffnen Sie zur Prüfung der Ablehnung **Eigene Trades**. Im Referenzlauf wurde am 2. März um 06:45 UTC eine Einheit verkauft. Der Kauf von zwei Einheiten am 3. März um 06:30 UTC sollte die Position drehen. Greift die Volumenregel, fehlt diese Ausführung. Suchen Sie nach der Warnung der Strategie zu diesem Zeitpunkt. Entfernen Sie die zu prüfende Regel in der Emulation an einer separaten Kopie. Wiederholen Sie den Test mit ansonsten unveränderten Einstellungen und prüfen Sie, ob der Kauf wieder erscheint.

## Siehe auch

[Allgemein](common.md)
