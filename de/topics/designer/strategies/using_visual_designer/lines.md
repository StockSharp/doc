# Linien

Die Strategie im Designer ist ein Schema aus einer Gruppe von Elementen und Verknüpfungen zwischen ihnen, den sogenannten Verbindungen. Jede Verbindung führt vom Ausgabeparameter eines Würfels zum Eingabeparameter eines anderen Würfels. Normalerweise sind alle Verbindungslinien grau, aber wenn Sie auf den Würfel zeigen, zu dem sie gehören, werden die Linien schwarz dargestellt.

![Linien Bildschirmfoto](../../../../images/designer-line-00.png)

Jede Verbindung kann hervorgehoben werden, indem Sie darauf zeigen und mit der linken Maustaste klicken. Die ausgewählte Verbindung wird an den Linienenden mit Kreisen markiert; wenn Sie diese greifen, können Sie die Linie umleiten. Wenn Sie bei ausgewählter Linie die Taste Del drücken, wird sie gelöscht.

Sie können Parameter gleicher Farbe (also gleicher Datentypen) miteinander verbinden, mit Ausnahme der folgenden Parametertypen:

- Der Parameter **schwarz** kann beliebige Daten akzeptieren. Meist werden diese Parameter verwendet, um Signale für Aktionen innerhalb des Elements zu übergeben. Zum Beispiel speichert das Element [Variable](elements/data_sources/variable.md) einen Wert und gibt ihn an den Ausgang weiter, wenn es ein Signal empfängt.
- Der Parameter **grün** kann verschiedene vergleichbare Datentypen akzeptieren. Zum Beispiel numerische Werte, Indikatorwerte, Zeichenfolgen usw.

## Wie man die Quelle einer Branch ersetzt

Stellen Sie sicher, dass beide Enden der ausgewählten Linie sichtbar sind. Verschieben Sie ihr Ende auf einen mit dem zweiten Quellpunkt kompatiblen Anschluss. Prüfen Sie den Anfang der Linie an einem anderen Indikator – sein Anfang muss an der ursprünglichen Quelle bleiben. Um die Entfernung zu überprüfen, wählen Sie eine Linie aus und löschen Sie sie, dann wiederherstellen Sie die Verbindung. Linienabschnitte auf dem Canvas erzeugen keine gemeinsame Verbindung.

![Zwei Verbindungen von einer Quelle zu verschiedenen Indikatoren](../../../../images/designer-independent-links.png)

## Empfohlene Inhalte

[Ereignismodell](event_model.md)
