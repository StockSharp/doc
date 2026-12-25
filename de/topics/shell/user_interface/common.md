# Allgemein

Die Registerkarte **Allgemein** zeigt, was von der Verbindung gekommen ist: Portfolios, Positionen, Orders, eigene Trades und Instrumente.

![Shell Allgemein 00](../../../images/shell-common-00.png)

Der Bereich besteht aus einzelnen Panels. Jedes davon kann an seiner Überschrift an eine andere Stelle gezogen werden, der Bereich kann vertikal oder horizontal geteilt werden, und ein Panel kann in ein eigenes Fenster abgekoppelt und wieder angedockt werden. Die Anordnung wird mit der Schaltfläche **Layout speichern...** in der Befehlsleiste gespeichert und beim nächsten Start wiederhergestellt.

| Panel | Was es zeigt |
|---|---|
| **Positionen** | Portfolios und Positionen entsprechend ihnen |
| **Aufträge** | Orders und Ablehnungen der Registrierung |
| **Eigene Trades** | eigene Trades |
| **Instrumente** | ausgewählte Instrumente und ihre Preise |

Solange keine Verbindung besteht, sind die Panels leer, und die Statusleiste unten im Fenster zeigt einen Hinweis, dass Sie sich verbinden müssen.

Rechts in der Befehlsleiste wird angezeigt, wie viele Instrumente, Portfolios, Orders und Trades sich gerade im Bereich befinden.

## Zwei Futures-Verträge überwachen

Nach [Verbindung mit Binance Futures Demo](../connections_settings.md) enthält das Instrumentenverzeichnis bereits die verfügbaren Verträge. Die Beobachtungsliste kann zu diesem Zeitpunkt leer sein.

1. Öffnen Sie **Instrumente** und klicken Sie auf **+**. Im Feld oberhalb der Tabelle mit dem Label **Im Speicher** geben Sie `BTCUSDT` ein.
2. Wählen Sie die Zeile mit dem genauen Code `BTCUSDT` und Handelsplatz `BNBFT`. In der Liste können Verträge mit einem Datum im Namen vorkommen. Nutzen Sie die rechte Pfeil-Taste, um den ausgewählten Termingeschäft in die **Aktiviert**-Liste zu verschieben.
3. Ersetzen Sie die Suchanfrage durch `ETHUSDT`, fügen Sie ein zweites Vertragsangebot hinzu und klicken Sie auf **OK**. Beide Zeilen sollten in der Tabelle bleiben.

![Zwei Terminkontrakte in der Auswahlliste](../../../images/shell-watch-pair-00.png)

Nach Empfang der Angebote vergleichen Sie die Preise der neuesten Handelsaktionen. Klicken Sie auf jede Zeile, um rechts die Tickgröße, das Volumen-Schritt und das Mindestvolumen anzuzeigen. Angebote können zu unterschiedlichen Zeiten auftreten.

![Zwei Kontraktkurse und Parameter des ausgewählten ETHUSDT](../../../images/shell-watch-prices-00.png)

Um einen Vertrag zu entfernen, wählen Sie ihn in der rechten Liste aus und klicken Sie auf die linke Pfeil. **Abbrechen** behält die ursprüngliche Auswahl bei, **OK** speichert die Änderung.

## Wie Operationen überprüft werden

Suchen Sie die Order unter **Aufträge** und überprüfen Sie ihre Nummer, den Status und die verbleibende Menge. Für diese Ordernummer im **Eigene Trades** können Sie eine oder mehrere Ausführungen finden. Im **Positionen** prüfen Sie die endgültige Menge für das gewünschte Portfolio und das Instrument. Eine Preisänderung in der Tabelle **Instrumente** bedeutet nicht unbedingt, dass ein Handel auf dem Konto erfolgt ist.

### Zwei Handelsvorgänge in einer Millisekunde

Im Demo-Beispiel betrug die Position vor dem Verkauf 0,003. Eine einzelne Order für 0,006 führte zu zwei Ausführungen um 06:52:39,565 UTC. Die erste Ausführung betrug 0,0012 bei 47 200 und die zweite 0,0048 bei 47 198,30. Die beiden Zeilen weisen unterschiedliche Trade-IDs auf und dieselbe Order-ID.

Addieren Sie die Füllmengen und überprüfen Sie die Position nach jedem Füllen. Der erste Vorgang ergibt eine Position von 0,0018 und der zweite bringt sie auf −0,003. Wenn nur eine Zeile pro Timestamp berücksichtigt wird, ergibt sich eine falsche Gesamtmenge und Position. Bei der Prüfung des Kontos müssen die Gebühren pro Füllung mit einbezogen werden.

## Empfohlene Inhalte

[Echtzeit](real_time.md)

[Protokolle](log.md)
