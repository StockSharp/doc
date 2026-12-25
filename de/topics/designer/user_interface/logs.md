# Protokoll-Panel

Zur Vereinfachung der Überwachung des Programmbetriebs gibt es ein spezielles **Protokolle**-Panel. Dieses Panel zeigt Meldungen aus allen Quellen, Strategien und Verbindungen an. Im **Protokolle**-Panel wird die Verschachtelung der Quellen als Baum dargestellt. Jeder übergeordnete Knoten enthält die Meldungen aller untergeordneten Quellen usw. bis zur untersten Ebene. Bei Strategien ermöglicht diese Hierarchie, untergeordnete Strategien zu sehen. Um das **Protokolle**-Panel zu öffnen, klicken Sie auf der Registerkarte **Allgemein** auf die Schaltfläche **Protokolle**.

![Designer Protokoll-Panel 01](../../../images/designer-panel-logs-01.png)

## Wie man die Ursache eines fehlgeschlagenen Startvorgangs findet

Erinnern Sie sich an die Startzeit. Im Log-Baum wählen Sie eine bestimmte Strategie aus und aktivieren Fehlermeldungen. Finden Sie die erste Nachricht nach dem Start. Zum Beispiel, wenn das Datum der Order falsch ist, passen Sie das Zeitintervall für Start- und Ende an und führen Sie die Berechnung erneut aus. Der vorherige Eintrag bleibt im Log, daher überprüfen Sie die Zeit des neuen Versuchs. Eine leere Handelsliste zeigt allein kein Fehler.

![Fehler im Protokoll der gewählten Strategie](../../../images/designer-strategy-log.png)

## Siehe auch

[Portfolios](portfolios.md)
