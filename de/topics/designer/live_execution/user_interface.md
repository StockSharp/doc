# Oberfläche

Öffnen Sie im Ordner **Live** die Handelskopie der Strategie. Wählen Sie im Menüband auf dem Tab **Live** das **Portfolio** und das **Instrument** aus. Mit **Start** führen Sie die Strategie aus, mit **Stoppen** halten Sie sie an.

![Handelskopie im Designer](../../../images/designer-interface-live-trade-00.png)

Der Strategietab zeigt das Chart, Aufträge, Ausführungen, Positionen und Statistiken. Weitere Ansichten öffnen Sie aus der Komponentengruppe. Siehe [Live-Einstellungen](../user_interface/components/live_settings.md).

Beim Hinzufügen einer Strategie zu **Live** erstellt Designer eine Kopie des ursprünglichen [Schemas](../strategies/using_visual_designer.md) oder [Codes](../strategies/using_code.md). Bearbeiten Sie das Original im Ordner **Backtest**. Wenn Sie die Handelskopie nach einer Änderung am Original starten, fragt Designer nach einer Aktualisierung.

![Abfrage zur Aktualisierung der Handelskopie](../../../images/designer-interface-live-trade-01.png)

- **Ja** übernimmt die Änderungen und startet die aktualisierte Kopie.
- **Nein** startet die gespeicherte Handelskopie.
- **Abbrechen** lässt die Strategie angehalten.

## Verbinden und eine Instanz einer Strategie starten

Prüfen Sie den Verbindungsstatus separat vom Strategiestatus im [Strategieübersicht](strategies_dashboard.md). Nach der Auswahl des Portfolios und des Instruments führen Sie nur die benötigte Zeile aus. Stellen Sie sicher, dass der Chart für dieses spezifische Dokument aktualisiert wird. Um zu beenden, wählen Sie die gleiche Zeile aus und warten auf Abschluss. Das Programm kann nach Beendigung der Strategieinstanz weiterhin verbunden bleiben.

## Siehe auch

[Verbindungseinstellungen](../connections_settings.md)
