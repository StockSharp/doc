# Kaufen/Verkaufen

Die Komponente **Kaufen/Verkaufen** ist eine Gruppe von Tickets. Jedes Ticket zeigt die besten Preise eines Instruments und platziert darauf Orders für das ausgewählte Portfolio. Ein Ticket wird mit der Schaltfläche ![Designer Schaltfläche Hinzufügen 00](../../../../images/designer-creation-tool-00.png) hinzugefügt; bei der ersten Verbindung legt das Panel selbst Tickets für die ersten Instrumente des Handelsplatzes an.

![Terminal Kaufen Verkaufen 00](../../../../images/terminal-buy-sell-00.png)

## Einstellungen des Tickets

Die Schaltfläche mit dem Zahnrad unter einem Ticket öffnet seine Einstellungen: **Instrument**, **Portfolio**, **Arbeitsvolumen**, die **Tiefe** des Orderbuchs und welche Blöcke das Ticket zeigt:

- **Limit-Orders** — die Schaltflächen **Kaufen** und **Verkaufen** mit einem Preisfeld dazwischen; die Schaltflächen neben dem Feld setzen den besten Geld- oder Briefkurs darin ein;
- **Marktorders** — **Kaufen**, **Verkaufen**, **Position schließen** und **Position umkehren** zum Marktpreis;
- **Alles abbrechen** — eine Schaltfläche, die alle Orders für das Instrument des Tickets storniert.

![Einstellungen eines Tickets im Terminal](../../../../images/terminal-buy-sell-01.png)

Das Instrument des Tickets kann geändert werden, indem man eine Zeile aus den [Instrumenten](instruments.md) auf das Ticket zieht; wenn man eine Zeile aus den [Positionen](positions.md) zieht, übernimmt das Ticket deren Instrument und Portfolio.

## Tastenkürzel

Das Ticket des Panels **Kaufen/Verkaufen** im gerade geöffneten [Arbeitsbereich](../workspace.md) reagiert auf Tasten: **F9** — zum Marktpreis kaufen, **F10** — zum Marktpreis verkaufen, **Esc** — alle Orders stornieren. Solange der Cursor in einem Eingabefeld steht, wirken die Tasten nicht.

> [!WARNING]
> **F9** und **F10** senden echte Marktorders ohne Bestätigung an den Handelsplatz.

## Zwei Tickets und Eingabefokus

Klicken Sie auf **+**, um ein zweites Instrument zu öffnen. Jedes Orderticket hat ein eigenes Instrument, Portfolio und eine eigene Menge. Achten Sie nach einer Preisänderung darauf, wo sich der Cursor befindet. Im Eingabefeld beendet **Esc** die Bearbeitung. Außerhalb des Felds kann dieselbe Taste Orders stornieren. Testen Sie Tastenkürzel nur in einem Demoprofil.

## Eine Position schließen oder umkehren

Im Demobeispiel verbleibt nach dem Kauf von 0,0045 und dem Verkauf von 0,0015 eine Long-Position von 0,003. Im Eingabefeld für die Ordermenge steht weiterhin 0,0015. Im Einwegmodus erzeugt die grüne Schaltfläche zur Positionsumkehr eine Verkaufsorder über 0,006. Nach vollständiger Ausführung beträgt die Position −0,003. Die rote Schaltfläche zum Schließen erzeugt dafür eine Kauforder über 0,003.

Das Team berechnet das Volumen nach Position. Warten Sie auf eine Antwort auf den ersten Befehl und prüfen Sie [Ausführungen](trades.md) und [Position](positions.md), bis zum nächsten Klick.

## Empfohlene Inhalte

[Orderbuch](order_book.md)

[Level2](level_2.md)

[Hauptmenü](../ribbon.md)
