# Haltepunkte

Um einen Haltepunkt hinzuzufügen, wählen Sie den Würfel aus und klicken Sie auf die Schaltfläche ![Designer Fehlersuche 01](../../../../images/designer-debug-01.png)**Haltepunkt hinzufügen**. Haltepunkte werden mit einem roten Kreis hervorgehoben:

![Designer Haltepunkt 00](../../../../images/designer-debug-break-points-00.png)

Wenn der Haltepunkt an einem Element ausgelöst wird, ändert sich dessen Hintergrund in Hellrot.
Das Element wird automatisch ausgewählt, und das Panel **Elementparameter** zeigt seine Eigenschaften sowie die Werte der Eingabe- und Ausgabeparameter an.
Wenn Sie mit der Maus auf einen Eingabe- oder Ausgabeparameter zeigen, erscheint ein Hinweis mit dem Parameterwert.

![Designer Haltepunkt 01](../../../../images/designer-debug-break-points-01.png)

Haltepunkte können sowohl vor dem Start des Testprozesses als auch während des Testings der Strategie auf historischen Daten hinzugefügt werden.

Wenn Sie auf die Schaltfläche ![Designer Fehlersuche 01](../../../../images/designer-debug-01.png)**Haltepunkte** klicken, erscheint ein Fenster, in dem alle Haltepunkte angezeigt werden. Für jeden Haltepunkt kann eine zusätzliche Auslösebedingung festgelegt werden. Beispielsweise können Sie für ein logisches Signal den Wert **Wahr** festlegen. In diesem Fall hält der Haltepunkt nur an, wenn der Signalwert **Wahr** ist.

![Designer Haltepunkt 02](../../../../images/designer-stopping-point-02.png)

## Bruch am Ausgangsanschluss

Klicken Sie mit der rechten Maustaste auf den kleinen Ausgangsanschluss rechts vom **Kerzen**-Block. Fügen Sie einen Breakpoint hinzu und überprüfen Sie den Blocknamen und den Ausgabename in der Liste. Ein roter Punkt zeigt den Breakpoint an. Während des Rücktests zeigt der hervorgehobene Block den aktuellen Schritt an.

![Kerzenausgabe vor der Verarbeitung durch beide Durchschnitte](../../../../images/designer-candle-output-breakpoint.png)

Für eine numerische Ausgabe öffnen Sie die Eigenschaften des Punktes und legen die Grenzwerte fest. Identische Mindest- und Höchstwerte ermöglichen das Warten auf einen einzelnen Wert. Diese Grenzwerte definieren die Abbruchbedingung des Debuggers. Die Parameter des Blocks werden getrennt geändert.

## Stop an bestimmten Anschluss

Klicken Sie mit der rechten Maustaste auf den Eingangs- oder Ausgangsanschluss, den Sie überprüfen möchten. Damit können Sie den Moment erkennen, zu dem der Block seine Eingabe erhält, vom Moment abweichen, zu dem er das Ergebnis sendet. Führen Sie zum Breakpoint, wählen dann **Fortfahren** aus, um auf das nächste Ereignis zu warten. Klicken Sie erneut mit der rechten Maustaste auf den gleichen Anschluss, um diesen Breakpoint nur zu entfernen. Die anderen Markierungen bleiben unverändert.

## Empfohlene Inhalte

[Schrittweise Ausführung](step_by_step_execution.md)
