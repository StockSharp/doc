# Schnellstart

Starten Sie die installierte Anwendung oder [bauen Sie Shell aus Quellcode](installing_shell.md). Für den ersten Rücktest sind lokale Historie und eine Strategie aus der Verteilung ausreichend.

## Hauptfenster

Über die Registerkarten oben wechseln Sie zwischen [Allgemein](user_interface/common.md), [Echtzeit](user_interface/real_time.md) und [Emulation](user_interface/emulation.md). Unten unter [Protokolle](user_interface/log.md) sehen Sie die Meldungen der Strategie.

![Strategieliste, Einstellungen der gewählten Instanz und Ergebnisbereich](../../images/shell-run-workspace.png)

Alles, was Shell schreibt — Verbindungseinstellungen, Fensteranordnung, die Liste der Strategien, importierte Designer-Schemata und der lokale Kursspeicher —, liegt im Ordner `Data` neben der ausführbaren Datei.

## Eine Strategie an historischen Daten ausführen

1. Öffnen Sie **Emulation** und klicken Sie auf das grüne **+** im oberen Panel.
2. Wählen Sie **SMA-Strategie** aus und klicken Sie auf **OK**. Jede Auswahl fügt eine separate Instanz hinzu.

![Shell-Vorlagen mit ausgewähltem C# und Strategy.cs](../../images/shell-code-templates.png)

3. Klicken Sie auf das Schraubenschlüssel-Symbol in der neuen Strategiezeile. Im **Einstellungen**-Panel öffnen Sie **Parameter**. Prüfen Sie das Instrument, das `backtest`-Portfolio, das Volumen, den Kerzenintervall und die Perioden der gleitenden Durchschnitte.
4. Auf der **Historie**-Registerkarte geben Sie den Zeitraum, den Ordner und das Format für die gespeicherten Daten an. Keinen Zurück zur Strategiezeile und klicken Sie auf das grüne Dreieck links.
5. Warten Sie auf das Abschließen der Berechnung. Auf der rechten Seite öffnen Sie **Eigene Trades** und überprüfen Sie die erste Operation mit dem Label auf dem Diagramm. Wenn die Liste leer ist, prüfen Sie die [Verfügbarkeit der Historie](user_interface/emulation.md).

Um Ihr eigenes Logik zu testen, [wählen Sie einen Codevorlage und starten Sie den Debugger](create_strategy.md).

## Verbindung

Wechseln Sie zu den Verbindungseinstellungen und wählen Sie den benötigten Konnektor. Wie eine Verbindung eingerichtet wird, ist im Abschnitt [Verbindungseinstellungen](connections_settings.md) beschrieben.

Klicken Sie dann auf **Verbinden**. Der Zustand der Verbindung wird in der Statusleiste und neben der Schaltfläche angezeigt.

Nach dem Verbinden erscheinen auf der Registerkarte [Allgemein](user_interface/common.md) die Portfolios, Instrumente, Orders und eigenen Trades, die von der Verbindung empfangen wurden.

![Registerkarte Allgemein von Shell nach dem Verbinden](../../images/shell-common-00.png)

## Strategie im Handel

Wechseln Sie zur Registerkarte [Echtzeit](user_interface/real_time.md).

Beim ersten Start verwenden Sie das Demo-Konto. Fügen Sie eine Strategie über **+** hinzu, wählen Sie das Instrument und das Portfolio für diese spezifische Verbindung. Überprüfen Sie offene Orders und Position. Führen Sie nur die benötigte Zeile aus. Die Shutdown-Prozedur und die Kontoabgleichung werden in der [Echtzeit](user_interface/real_time.md) -Sektion beschrieben.

## Siehe auch

[Allgemein](user_interface/common.md)

[Echtzeit](user_interface/real_time.md)

[Emulation](user_interface/emulation.md)
