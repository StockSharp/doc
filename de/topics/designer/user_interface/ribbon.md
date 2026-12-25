# Menüband

## Wie man den erforderlichen Befehl findet

Wählen Sie **Allgemein → Marktdaten**. Geben Sie den Code ein und überprüfen Sie den Handelsplatz in der gefundenen Zeile. Befehl öffnet eine Referenzliste. Um Berechnungen durchzuführen, öffnen Sie das Strategiedokument aus **Schemas** und wechseln Sie zu **Rücktest**. Falls **Start** nicht verfügbar ist, prüfen Sie das aktuell aktive Dokument sowie den Status der vorherigen Berechnung. Befehle in der Gruppe **Komponenten** beziehen sich auf die ausgewählte Strategie.

![Instrument nach Kürzel und Handelsplatz suchen](../../../images/designer-market-panel.png)

Das wichtigste Element der Benutzeroberfläche von [Designer](../../designer.md) ist das **Menüband**, das sich am oberen Rand des Anwendungsfensters befindet. Das Menüband ermöglicht schnellen Zugriff auf die benötigten Befehle. Die Befehle sind in logischen Gruppen organisiert, die auf Registerkarten zusammengefasst sind. Um zur gewünschten Registerkarte zu wechseln, klicken Sie einfach auf deren Titel (Namen). Jede Registerkarte ist mit der Art der ausgeführten Aktion verknüpft.

1. Die Registerkarte **Allgemein**, die nach dem Start standardmäßig geöffnet wird, enthält Elemente, die in der Anfangsphase der Arbeit benötigt werden können. Über die Registerkarte **Allgemein** können Sie [Verbindungseinstellungen](../connections_settings.md), [Schemata-Panel](schemas.md), [Protokoll-Panel](logs.md), [Portfolios](portfolios.md), [Börsenplatz-Editor](boards.md) und [Erstellen eines Speichers für historische Daten](../market_data_storage/getting_started.md) öffnen. Außerdem können Sie auf der Registerkarte **Allgemein** Strategien hinzufügen, öffnen, löschen, importieren und exportieren. Wenn Sie Ihre Strategie mit der Community teilen möchten, können Sie dies über die Schaltfläche *Veröffentlichen* tun. Die danebenliegende Schaltfläche *Verfügbare Strategien* öffnet Algorithmen, die von Ihnen und anderen Benutzern veröffentlicht wurden. Rechts befinden sich Service-Schaltflächen zum Aufrufen der Hilfe sowie zur Kontaktaufnahme mit uns. Sie können ein Problem melden oder uns im Telegram-Chat schreiben.

![Designer Menüband 00](../../../images/designer-tape-00.png)

2. Die Registerkarte **Rücktest** wird automatisch geöffnet, wenn auf dem Panel [Schema](schemas.md) eine Strategie ausgewählt wird. Die Registerkarte **Rücktest** enthält die wichtigsten Elemente zum Erstellen, Debuggen, Testen und Optimieren von Strategien ([Strategie erstellen](../strategies/using_visual_designer.md), [Rücktestbeispiel](../backtesting/getting_started.md)). Auf dieser Registerkarte wird die Strategie außerdem für den realen Handel gestartet, und die benötigten Komponenten für Ihre Strategie werden ausgewählt: Chart, Orderbuch, Trades usw.

![Designer Menüband 01](../../../images/designer-tape-01.png)

3. Die Registerkarte **Live-Handel** ist speziell für den realen Handel vorgesehen. Details zu den Verbindungseinstellungen finden Sie unter [Verbindungseinstellungen](../connections_settings.md). Der reale Handel mit [Designer](../../designer.md) wird unter [Live-Handel](../live_execution/getting_started.md) beschrieben.

![Designer Menüband 02](../../../images/designer-tape-02.png)

4. Die Registerkarte **Cloud**. [Designer](../../designer.md) ist für die Arbeit mit Cloud-Diensten ausgelegt. Die Schaltfläche **Aufgaben** zeigt abgeschlossene *Cloud-Aufgaben*, die Schaltfläche **Instrumente** die in der Cloud verfügbaren Instrumente. In der Gruppe **Ferngesteuert** schaltet ein Schalter die Fernsteuerung von Strategien über den Telegram-Bot ein ([Bedienfeld](../../telegram_services/control_panel.md)), und die Schaltfläche **Kanäle** öffnet die Liste der Telegram-Kanäle, an die Designer Nachrichten sendet. Im Offline-Modus lässt sich die Fernsteuerung nicht einschalten, und solange das Profil beim Telegram-Bot nicht aktiviert ist, schlägt Designer vor, zum Bot zu wechseln, und öffnet dessen Seite.

![Designer Menüband 03](../../../images/designer-tape-03.png)

Unter macOS sind die wichtigsten Befehle von [Designer](../../designer.md) in der Systemmenüleiste dupliziert: Erstellen und Öffnen von Strategien, Panels, Verbindung, Einstellungen, Kompilierung, Debugging und Hilfe mit dem Fenster **Über das Programm**.

## Siehe auch

[Arbeitsbereich](workspace.md)
