# Hauptmenü

Unter der Titelleiste des Fensters von [Terminal](../../terminal.md) befindet sich die Menüleiste: **Verbinden**, **Einstellungen**, **Ansicht** und **Tools**. Am Ende der Leiste steht die Schaltfläche **Verbinden**: Sie verbindet Terminal mit allen [eingerichteten Verbindungen](../connection_settings.md), und solange die Verbindung besteht, heißt sie **Trennen**. Solange Terminal verbunden ist, sind die Einstellungen der Verbindungen und des Emulators nicht verfügbar.

In der Titelleiste können Sie die Sprache und das Design ändern, die Hilfe öffnen, ein Problem melden oder das StockSharp-Team kontaktieren.

![Leiste des Hauptmenüs im Terminal](../../../images/terminal-main-menu-00.png)

## Menüeinträge

- **Verbinden** — Verbinden und Trennen, [Verbindungseinstellungen](../connection_settings.md) und die Einstellungen des Emulators, der Orders auf echten Marktdaten ausführt, ohne sie an den Handelsplatz zu senden.
- **Einstellungen** — die [allgemeinen Einstellungen](../settings/common_settings.md) des Programms; **Layout speichern...** und **Layout zurücksetzen**, das die Panels an ihre ursprünglichen Plätze zurückbringt; das [Zurücksetzen der Einstellungen](../settings/reset_settings.md); die Fenster **Instrumente und Verbindungen** und **Portfolios und Verbindungen**, in denen einem Instrument oder einem Portfolio die Verbindung zugewiesen wird, über die damit gehandelt wird. Die Programmversion finden Sie unter **Über das Programm**.
- **Ansicht** öffnet die Einstellungen für den [Arbeitsbereich](workspace.md) und das Design. Hier können Sie Arbeitsbereiche anlegen oder umbenennen und die Fenster [Protokolle](logs.md), [Portfolios](portfolios.md), [Handelsplätze](board_editor.md), **Marktdaten**, [Nachrichten](components/news.md) und [Risiken](risk_management.md) öffnen.
- **Tools** — **Erstellung eines neuen Instruments**, **Neues Indexinstrument** aus mehreren Instrumenten und **Kontinuierliches Instrument** aus Futures mit verschiedenen Laufzeiten; das erstellte Instrument erscheint sofort in den [Instrumenten](components/instruments.md) des geöffneten Bereichs.

![Einträge des Hauptmenüs im Terminal](../../../images/terminal-main-menu-01.png)

## Tastenkürzel

| Tasten | Aktion |
|---|---|
| **F5** | verbinden oder trennen |
| **Ctrl+Shift+C** | Verbindungseinstellungen |
| **Ctrl+S** | das Layout speichern |
| **Ctrl+T** | das Design wechseln |
| **F1** | die Hilfe öffnen |
| **Alt+C**, **Alt+S**, **Alt+V**, **Alt+T** | das Menü **Verbinden**, **Einstellungen**, **Ansicht**, **Tools** öffnen |
| **F9** | im aktiven Ticket [Kaufen/Verkaufen](components/buy_sell.md) zum Marktpreis kaufen |
| **F10** | im aktiven Ticket zum Marktpreis verkaufen |
| **Esc** | Im offenen Menü — schließen Sie das Menü. Bei einem aktiven Ticket — stornieren Sie alle Aufträge |

Das aktive Ticket ist das Ticket des Panels **Kaufen/Verkaufen** im gerade geöffneten Arbeitsbereich. Die Tasten **F9**, **F10** und **Esc** wirken nicht, solange der Cursor in einem Eingabefeld steht.

> [!WARNING]
> **F9** und **F10** senden echte Marktorders ohne Bestätigung an den Handelsplatz.

## Siehe auch

[Arbeitsbereich](workspace.md)

[Komponenten](components.md)
