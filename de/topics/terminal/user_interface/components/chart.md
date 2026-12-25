# Chart

Die Komponente **Chart** ermöglicht das Zeichnen von Kerzen und Indikatoren für das ausgewählte Instrument.

![Terminal Grafik-Panel 00](../../../../images/terminal-panel-graphics-00.png)

In Avalonia befindet sich die Werkzeugleiste links vom Chart. Bei geringer Fensterhöhe scrollen Sie mit dem Mausrad über der Leiste. Die unterste Schaltfläche zeigt den gesamten geladenen Zeitraum an.

Wählen Sie oben die Kursdarstellung und das Kerzenintervall. **ƒx** öffnet das Menü zum Hinzufügen von Chartelementen. Das Symbol mit zwei Bereichen und einem Plus fügt unter dem Chart einen Bereich hinzu, etwa für einen Indikator.

In der Mitte finden Sie Trendlinie, Fibonacci-Retracement, Stift und Textmarker. Das Symbol mit den geometrischen Formen unter dem Marker öffnet die weiteren Zeichenwerkzeuge.

Unter **…** am unteren Rand können Sie Legende und Fadenkreuz einblenden, die Skalierung ändern und das Bild kopieren oder als PNG speichern. Die Handelsfunktionen hängen von der Anwendung ab.

Öffnen Sie das Menü **ƒx** oder klicken Sie mit der rechten Maustaste in den gewünschten Diagrammbereich, um Kerzen, Indikatoren, Aufträge oder eigene Ausführungen hinzuzufügen.

In der oberen linken Ecke jedes Charts werden alle grafischen Elemente angezeigt, die dem Chart hinzugefügt wurden. Wenn Sie das Kontrollkästchen für ein grafisches Element deaktivieren, wird dieses Element ausgeblendet.

Ein Klick auf das Zahnradsymbol öffnet die Einstellungen für das grafische Element.

![Einstellungen der Kerzenserie](../../../../images/terminal-candle-series-settings.png)

## Wie frühere Kerzen zu laden

Klicken Sie auf eine freie Stelle im Diagramm und drücken Sie **Home**. Am linken Rand der geladenen Daten fordert Terminal ältere Daten von der Quelle an. Warten Sie auf die Antwort. Drücken Sie erneut **Home** oder ziehen Sie das Diagramm zwischen zwei Kerzen nach rechts, um den neuen Anfang zu sehen.

Im Beispiel mit Halbstundenkerzen verschiebt sich das erste sichtbare Datum vom 10. Dezember auf den 29. November und beim nächsten Scrollen auf den 19. November. Prüfen Sie die Zeitachse und das Intervall in der Legende. Auch der Zoom beeinflusst die Zahl der sichtbaren Kerzen.

![Dreißigminutenkerzen nach dem Nachladen älterer Kursdaten](../../../../images/terminal-chart-older-history.png)

Die **End**-Taste bringt Sie zur letzten Kerze zurück. Wenn der Start nicht verschiebt, prüfen Sie den Graph-Fokus, die Verbindung und ob die Quelle eine frühere Historie besitzt. Linien von Indikatoren auf den geladenen Datenreihen können nach den Kernen erscheinen, da der vollständige Zeitraum für die Berechnung erforderlich ist.

## Einstellungen für Indikatorreihen und den Chartbereich

Öffnen Sie das Schraubenschlüssel in der Legende. Beginnen Sie mit der Periode und der Linienfarbe. Für zusätzliche Felder aktivieren Sie **Erweiterte Einstellungen**. Zwei Instanzen des gleichen Indikators können anhand der Periode in der Beschriftung und der Farbe unterschieden werden.

![Periode und Farbe eines der beiden gleitenden Durchschnitte](../../../../images/terminal-indicator-basic.png)

Passen Sie die Höhe des Bereichs zwischen den Charts an. Das Verschieben der Preisskala ändert die vertikale Skala. Um Serien vorübergehend zu vergleichen, deaktivieren Sie das Legende-Element. Um die Linie wiederherzustellen, aktivieren Sie das gleiche Legende-Element ohne erneute Konfiguration.

## Handel aus dem Chart

Aus dem Chart können Orders platziert, verschoben und storniert werden. Zuerst wird im Menü **…** der Schalter **Orders aus dem Chart platzieren** eingeschaltet, und in seinen Dropdown-Einstellungen werden **Instrument**, **Portfolio** und das Ordervolumen angegeben.

- Eine Kauforder wird mit **Ctrl+linke Maustaste** auf einem Preis im Chart platziert, eine Verkaufsorder mit **Ctrl+rechte Maustaste**.
- Die eigenen aktiven Orders sind im Chart als Linien auf ihren Preisen gezeichnet. Eine Linie kann gegriffen und zu einem anderen Preis gezogen werden — die Order wird verschoben; das Kreuz an der Linie storniert die Order. Die Schaltfläche **Orders stornieren** storniert alle Orders des Charts.
- Die Schaltfläche **Quick-Orders-Panel anzeigen** blendet über dem Chart ein Panel mit der Schaltfläche **Verkaufen** zum besten Geldkurs und der Schaltfläche **Kaufen** zum besten Briefkurs, dem Spread dazwischen und dem Ordervolumen ein. Das Panel kann an eine beliebige Stelle des Charts gezogen werden.

![Terminal Grafik-Panel 01](../../../../images/terminal-panel-graphics-01.png)

> [!WARNING]
> Orders aus dem Diagramm werden direkt an den Handelsplatz gesendet ohne Bestätigung. Die Verdeckung des schnellen Eingabefensters behält die Maus-Handel aktiv. Nach der Prüfung wird das Flag **Orders aus dem Chart platzieren** deaktiviert und die Liste der aktiven Orders überprüft.

## Einstellungen des Charts

Die Schaltfläche **Einstellungen** im Menü **…** öffnet das Einstellungsfenster des gesamten Charts: automatisches Scrollen und automatische Skalierung, Legende, Ansichtsbereich, Fadenkreuz, Tooltip, Werte auf den Achsen, FPS-Statistik und die Zeitzone, in der die Zeitachse beschriftet ist.

Klicken Sie mit der rechten Maustaste auf das Panel, um zusätzliche Schaltflächen zu verbergen oder zu zeigen. Das Diagramm behält diese Einstellung.

Die Schaltfläche **Zwischenablage (als Bild)** kopiert das Bild des Charts, damit Sie es in eine Nachricht oder ein Dokument einfügen können. Ein Rechtsklick auf ein Element des Charts öffnet ein Menü mit den Einträgen **Elementparameter…** und **Löschen**; im Menü des Chartbereichs gibt es **Einstellungen → Chartbereich…** und **Panel entfernen**. Ein Panel unter dem Chart lässt sich auch mit dem Kreuz in seiner Überschrift schließen.

Das Chart wird mit den Pfeiltasten **←** und **→** gescrollt, die Tasten **Home** und **End** springen zum Anfang und zum Ende der Daten, und **+** und **−** ändern den Maßstab.

Das Mausrad zoomt um den Zeiger. Mit **Umschalt** und Mausrad verschiebst du den sichtbaren Zeitraum, mit **Strg** und Mausrad den Preisbereich. Halte die linke Maustaste auf einer freien Stelle im Chart gedrückt und ziehe, um die Ansicht auf beiden Achsen zu verschieben.

Ein Doppelklick in die freie Chartfläche oder auf die Zeitachse zeigt den gesamten geladenen Zeitraum. Ein Doppelklick auf die Preisachse passt sie an die sichtbaren Daten an und behält den Zeitraum bei.

![Einstellungsfenster des Charts im Terminal](../../../../images/terminal-panel-graphics-02.png)

## Kursdarstellung auswählen

Öffnen Sie die Stilauswahl in der Werkzeugleiste. Kerzen und OHLC-Balken zeigen alle vier Kurse einer Periode. Mit einer Schlusskurslinie vergleichen Sie Schlusskurse ohne Kerzendochte. Weitere Linien zeigen Eröffnung, Hoch oder Tief. Auch Flächencharts und Point-and-Figure-Charts stehen zur Wahl.

Aktivieren Sie für den Box-Chart und das Cluster-Profil beim Hinzufügen der Kerzenreihe die Option **Volumenprofil**. Die aus einzelnen Trades gebildete Reihe enthält dann das Volumen je Preisstufe.

![Kerzenstile in Terminal](../../../../images/designer-schedule-04.png)

Bei einem Box-Chart können Kerzen zusätzlich gruppiert werden; die Gruppierungsreihenfolge wird in den Feldern für den Multiplikator des 2. Zeitrahmens und den Multiplikator des 3. Zeitrahmens festgelegt.

![Gruppierung für den Box-Chart](../../../../images/designer-schedule-05.png)

## Kursbewegung einzeichnen

Öffnen Sie die **Zeichenwerkzeuge** in der Werkzeugleiste. Setzen Sie alle Punkte einer Zeichnung im selben Bereich. Liegt ein Indikator unter dem Kurschart, schließen Sie die Zeichnung im Kursbereich ab.

- **Paralleler Kanal.** Klicken Sie auf zwei Tiefpunkte für die erste Grenze. Ein Klick auf einen Hochpunkt legt die Breite fest. Für eine waagerechte zweite Grenze wählen Sie einen flachen Kanal.
- **Fibonacci-Retracement.** Markieren Sie Anfang und Ende der Bewegung. Für eine Erweiterung setzen Sie den dritten Punkt an das Ende der Korrektur. Das Menü enthält auch Zeitzonen, Bögen, Kreise und Keile.
- **Long- oder Short-Position.** Markieren Sie Einstieg, Risikoniveau und Ziel. Die Zeichnung zeigt das Verhältnis von Risiko zu Ertrag. Dabei wird kein Auftrag gesendet.

Im Minutenchart von `BTCUSDT@BNBFT` markiert der Kanal links einen Anstieg. Rechts ist das Ziel der Long-Position anderthalbmal so weit vom Einstieg entfernt wie das Risikoniveau.

![Paralleler Kanal sowie Risiko- und Gewinnzone im Kerzenchart](../../../../images/chart-channel-risk.png)

Stellen Sie dieselbe Serie auf die Schlusskurslinie um. Markieren Sie den oberen Punkt einer Abwärtsbewegung und dann das Tief. Die 50-%-Linie liegt in der Mitte zwischen beiden Kursen.

![Fibonacci-Niveaus auf der Schlusskurslinie](../../../../images/chart-close-fibonacci.png)

### Muster und Ankerpunkte

Wählen Sie unter den harmonischen Mustern **ABCD** aus. Klicken Sie nacheinander auf die Wendepunkte A, B, C und D. Bei **XABCD** beginnen Sie mit X. Ein Elliott-Dreieck hat sechs Punkte von 0 bis E. Setzen Sie alle Punkte einer Zeichnung in denselben Bereich.

![Vier Punkte des ABCD-Musters mit aktivem Radierer links](../../../../images/gui-chart-panel-tools.png)

Wählen Sie im Menü **Fibonacci** die Kreise. Der erste Punkt legt den Mittelpunkt fest, der zweite den äußeren Radius. Für einen Sektor markieren Sie den Mittelpunkt und beide Schenkel des Winkels. Bei einem Bogen bestimmen Sie mit zwei Punkten die Enden und mit dem dritten die Krümmung.

![Fibonacci-Kreise links und ein Sektor rechts](../../../../images/chart-fibonacci-circles.png)

### Freihandzeichnen und Löschen

Ziehen Sie den Stift mit gedrückter linker Maustaste. Unter der halbtransparenten Markierung bleiben die Kerzen sichtbar. Klicken Sie für einen Linienzug auf die Eckpunkte und drücken Sie **Enter**.

![Markierte Hochs und mit dem Stift nachgezeichnete Tiefs](../../../../images/chart-freehand.png)

Klicken Sie mit dem Radierer auf eine Linie oder ziehen Sie ihn über mehrere Zeichnungen. **Esc** beendet den Radiermodus. Der Papierkorb löscht alle bearbeitbaren Zeichnungen. Sperren Sie Objekte, die erhalten bleiben sollen, in der Zeichnungsliste. **Ctrl+Z** stellt die gelöschte Gruppe in einem Schritt wieder her. **Ctrl+Y** wiederholt das Löschen.

### Zeichnung bearbeiten

Wählen Sie die Figur und ziehen Sie einen Ankerpunkt. Ein Doppelklick öffnet die Einstellungen. In der Objektliste finden Sie überdeckte Zeichnungen und können sie ausblenden, sperren oder duplizieren.

**Esc** bricht die laufende Zeichnung ab. **Delete** entfernt die Auswahl.

![Zeichnungen im Terminal-Chart](../../../../images/terminal-chart-annotations.png)

## Siehe auch

[Aufträge](../../../designer/user_interface/components/orders.md)
