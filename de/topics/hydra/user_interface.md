# Benutzeroberfläche

Das Fenster von [Hydra](../hydra.md) besteht aus einem Menü, einer Befehlsleiste darunter, den Panels **Aufgaben** und **Analytik** links, dem Panel **Protokolle** unten und Dokumenten in der Mitte: Panels von Quellen, Werkzeugen und Marktdaten. Unten im Fenster befindet sich die Statusleiste.

![Hydra • Binance, ByBit A, ByBit B](../../images/hydra-user-interface-00.png)

## Menü

- **Datei** — Hinzufügen von [Quellen](data_sources.md) und Werkzeugen, [allgemeine Einstellungen](misc/settings.md), [Proxy-Einstellungen](misc/network_settings.md), [Zurücksetzen der Einstellungen](misc/settings_reset.md) und Beenden.
- **Marktdaten** — Panels zur Anzeige der Marktdaten des Speichers: Instrumente, Börsensegmente, Trades, Orderbücher, Kerzen, Orderprotokoll, Level 1, Nachrichten, Transaktionen, Positionen sowie das [Chart](working_with_data/chart.md), die Analytik und die Optionstafel.
- **Importieren** — [Import](importing.md) von Daten aus Dateien, [Synchronisierung](misc/synchronization.md) des Speichers und Aufbau seines Index.
- **Server** — der [Servermodus](server_mode/settings.md): Einschalten, Netzwerkeinstellungen, Benutzer und Abonnements der Clients.
- **Ferngesteuert** — Fernsteuerung von Hydra über den Telegram-Bot ([Bedienfeld](../telegram_services/control_panel.md)) und das Fenster **Kanäle** mit der Liste der Telegram-Kanäle, an die Hydra Nachrichten sendet.

Über das Globussymbol in der Titelleiste wechseln Sie die Sprache. Daneben finden Sie die Schaltflächen für das Design und den Support. Die Hydra-Version steht unter **Datei → Über das Programm**.

Unter macOS wandert das Menü in die Systemmenüleiste.

## Befehlsleiste

Mit der Symbolleiste unter dem Menü starten und stoppen Sie Aufgaben, fügen Quellen hinzu, öffnen die Instrumentenliste und zeigen Daten in einer Tabelle oder einem [Chart](working_with_data/chart.md) an.

## Aufgaben

Im Panel **Aufgaben** links sind die Aufgaben in die Gruppen **Quellen** und **Tools** aufgeteilt. Eine Gruppe zeigt die Anzahl ihrer Aufgaben und die Schaltfläche **+**, die eine neue hinzufügt. Eine Aufgabe zeigt einen Punkt (grün, wenn die Aufgabe aktiviert ist), ein Symbol, einen Namen, eine Zeile mit ihrem aktuellen Zustand und einen Schalter; das Uhrsymbol zeigt, dass für die Aufgabe eine Arbeitszeit festgelegt ist. Ein Doppelklick öffnet das Panel der Aufgabe, ein Rechtsklick ein Menü mit den Einträgen **Öffnen** und **Löschen**.

![Aufgaben • Quellen](../../images/hydra-user-interface-01.png)

Solange in der Mitte des Fensters nichts geöffnet ist, wird dort ein Begrüßungsbildschirm mit den Schaltflächen **Quellen hinzufügen** und **Tools hinzufügen** angezeigt.

Während eine lange Arbeit läuft — zum Beispiel ein großer Speicher gelesen oder eine Quelle hinzugefügt wird —, ist das Fenster mit einer halbtransparenten Überlagerung bedeckt, die beschreibt, was gerade geschieht.

## Panel der Aufgabe

Klappen Sie ein Instrument auf. Für jeden Datentyp sehen Sie Zeitraum, Status und Anzahl der Datensätze. Wählen Sie eine Zeile aus, um den Zeitraum unter der Tabelle zu ändern. So können Sie für **Ticks** und **m5**-Kerzen unterschiedliche Zeiträume festlegen. Rechts finden Sie die Verbindungs- und Aufgabeneinstellungen.

![Binance • Datentypen](../../images/hydra-user-interface-02.png)

## Statusleiste

Die Statusleiste zeigt die Anzahl der Instrumente, den Verbindungsstatus und die Menge der empfangenen Daten an. Rechts sehen Sie den aktuellen Vorgang und den Speicherverbrauch.

## Siehe auch

[Erster Start](first_start.md)

[Datenquellen](data_sources.md)
