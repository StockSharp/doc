# Ausführungen

Die Komponente **Ausführungen** ist eine Tabelle mit Trades, die vollständige Informationen zu allen Trades der Strategie anzeigt:

![Designer Transaktion 00](../../../../images/designer-trades-00.png)

Um eine einzelne Operation zu überprüfen, finden Sie die Ordernummer in der Tabelle [Aufträge](orders.md), dann suchen Sie deren Ausführung in den Trades. Vergleichen Sie Zeit, Richtung, Preis und Volumen. Falls es mehrere Ausführungen gibt, berücksichtigen Sie jede einzelne. Überprüfen Sie das Ergebnis anhand des [Position](positions.md)-Änderungsverlaufs. Der Orderpreis und der Ausführungspreis können sich unterscheiden.

## Mehrere Ausführungen für eine Order

Wählen Sie die Zeilen mit der gleichen Ordernummer aus und summieren Sie die Mengen. In diesem Beispiel bedeuten drei Ausführungen insgesamt 0,612 eines sofortigen Verkaufsorders für 0,615. Nur der verbleibende Betrag von 0,003 wird storniert. Um den durchschnittlichen Ausführungspreis über mehrere Preise zu berechnen, multiplizieren Sie jeden Preis mit seiner ausgeführten Menge, summieren die Produkte und teilen das Ergebnis durch die Gesamtmenge der ausgeführten Mengen.

![Verkaufsorder mit Ausführungen zu mehreren Preisen](../../../../images/designer-partial-fills.png)

## Empfohlene Inhalte

[P&L-Kurve](pnl_equity.md)
