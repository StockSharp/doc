# Optionsquotierung

![Optionsquotierung Bildschirmfoto](../../../../../../images/designer-quoting-00.png)

Der Würfel wird verwendet, um Optionen gemäß den angegebenen Parametern zu quotieren.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).
- **Volumen** - das Quoting-Volumen.

### Ausgehende Anschlüsse

- **Auftrag** - die registrierte Order, die verwendet werden kann, um über das Element **Trades nach Order** Trades dafür zu erhalten und sie mit dem Würfel **Diagrammbereich** im Chart anzuzeigen.

### Parameter

- **Quoting** - der Parameter, nach dem das Quoting durchgeführt wird. Mögliche Werte sind **Volatilität** (das Quoting-Volumen folgt den angegebenen Volatilitätsgrenzen) oder **Theoretischer Preis** (das Quoting-Volumen folgt den angegebenen Grenzen des theoretischen Preises).
- **Richtung** - die Quoting-Richtung kann die Werte Kauf und Verkauf annehmen.
- **Minimum** - der Mindestwert für Volatilität oder theoretischen Preis.
- **Maximum** - der Höchstwert für Volatilität oder theoretischen Preis.

## Wie die Angebotsbegrenzungen im Emulator überprüfen

Bei einem offline-Test mit historischen Daten wählen Sie `RIM5@FORTS` als das zugrunde liegende Instrument aus. Übergeben Sie das Call-Option-Modell und den Volumenwert an den Preisschaltblock. Prüfen Sie die Tabelle mit Orders, um zu bestätigen, dass die Order für die Option gilt.

Um zu überprüfen, stellen Sie zwei Preisauswirkungen gegenüber dem theoretischen Preis ein, beispielsweise −600 und −540 Punkte. Für jede Preisanpassung vergleichen Sie den neuen Bereich mit dem aktuellen Zustand der bestehenden Order. Prüfen Sie getrennt ihre Neubewertung und ihre eigene Ausführung.

![Verbindungen und Einstellungen für die Quotierung von Optionen](../../../../../../images/designer-option-quote.png)

## Empfohlene Inhalte

[Ausübungspreise](strikes.md)
