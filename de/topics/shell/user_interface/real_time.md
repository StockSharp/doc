# Echtzeit

Die Registerkarte **Echtzeit** verwaltet die im Handel gestarteten Strategien.

![Echtzeit Bildschirmfoto](../../../images/shell-real-time-00.png)

Für den Echtbetrieb richten Sie zunächst die [Verbindung](../connections_settings.md) ein und stellen sie her.

Klicken Sie oben in der Zeile der Strategie auf das Zahnrad. Unten links erscheinen die Parameter und Risikoregeln der Strategie. Rechts sehen Sie das Diagramm, die Statistik, Gewinn und Verlust, Aufträge, Ausführungen und die Überwachung.

## Erste Ausführung auf einem Demo-Konto

1. Stellen Sie sicher, dass Futures ausgewählt sind und der **Demomodus** für die Binance-Verbindung aktiviert ist. Im [Allgemeinen Bereich](common.md) überprüfen Sie, ob die Daten vom Handelsplatz eingetroffen sind.
2. Klicken Sie auf **+**, wählen Sie **SMA-Strategie** und bestätigen Sie die Auswahl. Geben Sie `BTCUSDT@BNBFT` ein. Klicken Sie auf die Lupe in der Zelle **CQG-Portfolio** und wählen Sie das Demo-Konto. Der Name des Handelsplatzes filtert nur die Liste. Der Betriebsmodus wird in den Verbindungseinstellungen festgelegt.
3. Prüfen Sie das Volumen, den Schritt und die Grenzwerte für dieses spezifische Instrument. Im Beispiel beträgt das Volumen `0,003`, die Intervalldauer 15 Minuten und die Perioden für die gleitenden Mittelwerte 80 und 30. Bevor Sie beginnen, überprüfen Sie die Position und die aktiven Aufträge.
4. Klicken Sie auf das grüne Dreieck. Prüfen Sie die Startmeldung und warten Sie auf die Kerzen. Portfolio-Daten auf den Screenshots sind versteckt.

![SMA mit geladenen Kerzen auf einem Demokonto](../../../images/shell-live-start-00.png)

Ein Signal kann bei einer kurzen Laufzeit nicht auftreten. In unserem Beispiel kamen Kerzen, aber der Order- und Handelszähler blieben null. Wenn Operationen vorhanden sind, prüfen Sie sie auf den ausgewählten Tabs der Strategie und im [allgemeinen Bereich](common.md).

Klicken Sie auf das rote Quadrat und prüfen Sie die Stop-Meldung. Das Diagramm bleibt auf dem Bildschirm. Prüfen Sie die verbleibende Position und die aktiven Orders. Wenn der Handel mit dem Handelsplatz beendet ist, klicken Sie **Trennen** separat.

![Angehaltene Strategie bei aktiver Verbindung](../../../images/shell-live-stop-00.png)

## Schaltflächen

| Schaltfläche | Was sie tut |
|---|---|
| **Aktualisieren** | liest die Liste der Strategien erneut |
| **Hinzufügen** | öffnet das Fenster zur Auswahl einer Strategie |
| **Entfernen** | entfernt die ausgewählte Strategie aus dem Bereich |
| **Start** | startet die ausgewählte Strategie im Handel |
| **Stoppen** | stoppt sie |

## Strategietabelle

Jede Zeile ist eine Strategie. Die Spalten zeigen ihren Zustand und ihr Ergebnis:

| Spalte | Was sie zeigt |
|---|---|
| **Zustand** | Strategiezustand und Start/Stop-Buttons für diese Zeile |
| **Aktion** | Gear öffnet die Einstellungen dieser Instanz |
| **Online** | ob die Strategie Daten in Echtzeit empfängt |
| **Handel** | der Handelsmodus der Strategie |
| **Name** | der beim Hinzufügen festgelegte Name |
| **Portfolio**, **Instrument** | womit sie handelt |
| **Position** | die aktuelle Position |
| **Orderanzahl**, **Anzahl der Trades** | wie viele Orders platziert und wie viele Trades ausgeführt wurden |
| **P&L-Änderung**, **P&L (Diagramm)** | Gewinn und Verlust und ihre Entwicklung |
| **Realisierter Gewinn**, **Nicht realisierter Gewinn** | der geschlossene und der offene Teil des Ergebnisses |
| **Fehler** | der letzte Fehler der Strategie, falls es einen gab |

## Hinzufügen einer Strategie

Klicken Sie auf das grüne **+** im oberen Panel. In dem **Vorlagen**-Fenster wählen Sie eine vorbereitete Strategie oder Codevorlage aus. Die Schaltfläche **Importieren** ermöglicht es, eine [Kurve aus dem Designer](../run_strategies_from_designer.md) hinzuzufügen. Geben Sie dem Instanz eine klare Bezeichnung und klicken Sie auf **OK**.

![Shell-Vorlagen mit ausgewähltem C# und Strategy.cs](../../../images/shell-code-templates.png)

### Wie zwei Kopien von SMA zu unterscheiden

Zunächst führen Sie eine Prüfung im Simulationsmodus durch. Fügen Sie die **SMA-Strategie** zweimal hinzu. In der zweiten Zeile klicken Sie auf das Schraubenschlüssel-Symbol und ändern Sie die kurze Periode von 30 auf 20. Öffnen Sie das Schraubenschlüssel-Symbol in der ersten Zeile und überprüfen Sie, dass die Periode weiterhin 30 bleibt. Es ist schwierig, zwischen Kopien mit identischen Tabbezeichnungen zu unterscheiden. Es ist besser, sie von Anfang an unterschiedene Namen zuweisen.

![Zwei SMA-Instanzen und Einstellungen der ersten Zeile](../../../images/shell-instance-settings.png)

Um eine Instanz zu starten, klicken Sie auf das grüne Dreieck links neben ihrer Zeile. Klicken Sie auf das rote Quadrat daneben, um diese Instanz zu beenden. Prüfen Sie den Status der zweiten Zeile. Wenn die Verbindung aktiv ist, überprüfen Sie im [gemeinsamen Bereich](common.md) **Aufträge** und **Positionen**. Die Beendigung einer Strategie stellt allein nicht sicher, dass die Position geschlossen und alle Orders storniert wurden. Nach Wiederanschluss warten Sie auf neue Daten für das gleiche Portfolio.

## Wie das Schedule festlegen

Aktivieren Sie in den Strategieparametern **Arbeitszeit** und klicken Sie auf die Schaltfläche mit den drei Punkten. Der Zeitplaner im Bereich **Echtzeit** verwendet UTC. Berücksichtigen Sie den Zeitunterschied zur Ortszeit.

1. Setzen Sie das Enddatum des Zeitraums in der ersten Liste und klicken Sie auf **Hinzufügen**. Wählen Sie den erstellten Zeitraum aus.
2. Unter dem angrenzenden Liste geben Sie den Beginn und das Ende des Intervalls an und klicken Sie unter den Zeitfeldern auf **Hinzufügen**. Im Beispiel dauert ein regulärer Tag von 09:00:00 bis 17:59:59.
3. Für den verkürzten Montag wählen Sie **Monday** aus und fügen ihn der Liste der Sondertermine im Zeitraum hinzu. Klicken Sie auf die neue Zeile und fügen in der benachbarten Spalte eine spezifische Uhrzeit zwischen 10:00:00 und 15:59:59 ein. Die rechte Gruppe ermöglicht die Festlegung einer Ausnahme für einen bestimmten Tag.
4. Klicken Sie auf **OK**. Um zu überprüfen, öffnen Sie das Fenster erneut, wählen Sie einen Zeitraum und dann Montag. Bevor eine Zeile ausgewählt wird, ist die Liste der Intervalle leer.

![Reguläre Zeiten mit gesondertem Intervall für Montag](../../../images/shell-schedule-00.png)

Der Planer prüft die Zeit alle 30 Sekunden. Eine automatische Startfunktion ist während der ersten Minute des Intervalls möglich. Wenn Shell um 09:05 geöffnet wird, während das Intervall um 09:00 beginnt, ist diese Minute bereits verstrichen. Außerhalb des Arbeitsintervalls wird der laufende Strategie abgebrochen. Die Deaktivierung des Flags deaktiviert diese Befehle.

## Siehe auch

[Allgemein](common.md)

[Emulation](emulation.md)
