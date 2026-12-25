# Strategie-Dashboard

Ein Klick auf die Schaltfläche **Panel** ![Designer Strategie-Panel 00](../../../images/designer-panel-strategies-00.png) im Tab **Live-Handel** öffnet das Panel **Live-Handel**.

![Designer Strategie-Panel 01](../../../images/designer-panel-strategies-01.png)

Das Panel **Live-Handel** ist eine Tabelle, die alle zu **Live-Handel** hinzugefügten Strategien anzeigt. Im Panel **Live-Handel** können Sie den aktuellen Zustand der Strategie anzeigen und die Strategie mit den Schaltflächen ![Designer Schaltungs-Panel 02](../../../images/designer-panel-circuits-02.png), ![Designer Schaltungs-Panel 03](../../../images/designer-panel-circuits-03.png) starten oder stoppen.

Über der Tabelle befinden sich die Schaltflächen **Alles starten** und **Alles stoppen**, die alle Strategien der Tabelle auf einmal starten und stoppen, sowie die Schaltfläche **Einstellungen** der ausgewählten Strategie: Sie öffnet das Fenster mit den Einstellungen ihrer Fernsteuerung, dasselbe, das die Einstellungsschaltfläche in der Zeile der Strategie öffnet.

![Designer Strategie-Panel 02](../../../images/designer-panel-strategies-02.png)

- Die erste Spalte ist für das Starten/Stoppen der Strategie zuständig.
- Die zweite Spalte ist für Strategieeinstellungen vorgesehen.
- **Online** zeigt an, ob alle Strategieindikatoren gebildet wurden und alle Abonnements in einen **Online**-[Zustand](../../api/market_data/subscriptions.md) gewechselt sind.
- **Handel** ermöglicht das Ändern der verfügbaren Operationen. Sie können zum Beispiel das Öffnen neuer Positionen oder das Erhöhen bestehender Positionen verbieten.
- **Position** zeigt die aktuelle Position für das Instrument der Strategie. Durch Klicken auf die Kreuz-Schaltfläche wird die Position geschlossen.
- Die übrigen Spalten zeigen die aktuellen Handelsstatistiken der Strategie.

Ein Doppelklick auf eine ausgewählte Zeile öffnet das Panel mit der Strategie.

## Prüfen Sie auf doppelte Starts

Stellen Sie die Verbindung zur Demoumgebung her und wählen Sie die Zeile `Sample candles`. Starten Sie nur diese Instanz. Stoppen Sie sie nach der ersten Aktualisierung des Diagramms, warten Sie auf den Statuswechsel und starten Sie sie erneut. Vergleichen Sie die Zeit der letzten Kerze, die Aufteilung der Diagrammbereiche und die Anzahl der Durchläufe. Der zweite Start sollte ohne erneutes Öffnen der Registerkarte funktionieren.

Die Befehle **Alles starten** und **Alles stoppen** gelten für mehrere Zeilen. Um eine einzelne Instanz zu überprüfen, verwenden Sie die individuellen Aktionen. Nach Abschluss prüfen Sie **Aufträge**, **Ausführungen** und **Positionen**.

![Laufende Demostrategie in der Übersicht](../../../images/designer-demo-strategy.png)

## Empfohlene Inhalte

[Beispiel für Live-Ausführung](live_execution_sample.md)
