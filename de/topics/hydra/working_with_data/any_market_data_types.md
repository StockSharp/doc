# Beliebige Marktdatentypen

[Hydra](../../hydra.md) ermöglicht die Verwendung alternativer Datentypen, um verschiedene Arten von Marktdaten zu erhalten.

Dies ist erforderlich, wenn die Quelle das Herunterladen der benötigten Marktdaten nicht ermöglicht. So können zum Beispiel mehrere Marktdatentypen gleichzeitig verwendet werden, um das **Orderbuch** zu erstellen.

WICHTIG\! **Orderbuch** kann aus **Orderprotokoll** oder **Level 1** erstellt werden, sofern diese Datentypen die besten Preise enthalten.

Aus **Level 1** entsteht ein Orderbuch nur aus den besten Preisen — je eine Zeile für Kauf und Verkauf. Ein Orderbuch über die gesamte gewählte Tiefe wird aus dem **Orderprotokoll** erstellt: Es enthält jede platzierte, stornierte und ausgeführte Order.

Beachten Sie, dass **Level 1**-Werte aus jeder Quelle heruntergeladen werden können, die Echtzeit-Marktdaten bereitstellt. **Level 1** kann auch durch [Konvertierung](../tasks/converter.md) aus dem **Orderbuch** erhalten werden.

Für die Erstellung gehen Sie wie folgt vor:

1. Wählen Sie den Zeitraum und das Instrument aus, für die Sie Marktdaten erhalten möchten.![Hydra Panel zum Erstellen eines Orderbuchs aus dem Orderprotokoll](../../../images/hydra-level-1-build-depth-data.png)
2. Wählen Sie das Feld **Erstellen aus** aus und wählen Sie den erforderlichen Datentyp.![Hydra Datenerstellungstyp](../../../images/hydra-type-build-data.png)

   WICHTIG\! Wenn **Orderbuch, Orderprotokoll, Level 1** als Quelle für die Kerzenerstellung ausgewählt sind, erscheint eine Auswahl zusätzlicher Parameter.![Hydra erweiterte Eigenschaften für Datenerstellung](../../../images/hydra-ext-proper-build-data.png)
3. Nachdem Sie die Parameter festgelegt haben, klicken Sie auf die Schaltfläche ![Hydra Kerzen](../../../images/hydra-candles.png).![Hydra Ergebnis der Erstellung eines Orderbuchs aus dem Orderprotokoll](../../../images/hydra-level-1-build-depth-data-result.png)

Zum Erstellen von **Kerzen** ist auch die Option verfügbar, Kerzen mit größerem Zeitrahmen aus Kerzen mit kleinerem Zeitrahmen zu erstellen.

Wenn zum Beispiel Kerzen mit einem Zeitrahmen von 1 Minute vorhanden sind, können Sie daraus Kerzen mit einem Zeitrahmen von 5 Minuten erstellen, indem Sie in der Zeile **Erstellen aus** den entsprechenden Typ auswählen.

**Sehen Sie sich das [Video-Tutorial](../videos/building_order_books.md) an**

## Warum unterscheidet sich die Tiefe des Orderbuchs?

Vergleichen Sie einen Moment für drei **Aufbauen aus**-Optionen. Gespeicherte Levels werden in den Schnappschüssen angezeigt. Wenn nur aus den besten Preisen gebaut wird, zeigt Level 1 den besten Biet- und den besten Angebotspreis an. Wenn aus der Orderprotokolldatei gebaut wird, hängt das Ergebnis von der Reihenfolge der Bestellregistrierungen, Ausführungen und Stornierungen ab.

Nach der Änderung der Quelle drücken Sie **Suchen** erneut. Passen Sie den besten Angebot vor der Ausführung und nach der Ausführung des Auftrags an. Wenn kein Volumen auf dieser Stufe vorhanden ist, sollte der beste Preis auf den nächsten verfügbaren Preis gesetzt werden. Für die Überprüfung speichern Sie die Zeit des Schnappschirms und die Konstruktionsmethode.
