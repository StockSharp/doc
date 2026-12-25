# Erste Strategie

Zum Erstellen von Strategie-Schemas und zusammengesetzten Elementen sowie zum Testen der erhaltenen Strategien auf historischen Daten können Sie das Beispiel einer Strategie mit gleitendem Durchschnitt (SMA) verwenden. Es führt Sie durch den vollständigen Ablauf vom Erstellen einer Strategie bis zu deren Test und Debugging. Die Strategie mit gleitendem Durchschnitt (SMA) befindet sich im Ordner **Backtest** des Panels **Schemata**.

1. Erstellen Sie eine neue Strategie aus Würfeln, wie unter [Code verwenden](../using_code.md) beschrieben. Um eine neue Strategie hinzuzufügen, klicken Sie auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01.png) auf der Registerkarte **Allgemein** und wählen **Strategie** aus. Alternativ klicken Sie mit der rechten Maustaste auf den Ordner **Backtest** im Panel **Schemata** und klicken im Dropdown-Menü auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01.png).

![Designer Erstellung einer Strategie 00](../../../../images/designer-creation-of-strategy-00.png)

Nach dem Klicken auf die Schaltfläche **Hinzufügen** ![Designer Schaltungs-Panel 01](../../../../images/designer-panel-circuits-01.png) im Ordner **Backtest** des Panels **Schemata** erscheint eine neue Strategie. Im Arbeitsbereich erscheint ein neuer Tab mit der Strategie; beim Wechsel dorthin wird automatisch die Registerkarte **Backtest** im Menüband geöffnet. Der Name der Strategie wird mit dem Eintrag **Umbenennen** im Kontextmenü des Panels **Schemata** geändert, und eine kurze Beschreibung wird direkt in der Spalte **Beschreibung** dieses Panels eingegeben.

![Designer Erstellung einer Strategie 01](../../../../images/designer-creation-of-strategy-01.png)

2. Öffnen Sie im Tab **Schema** die Panels **Palette** und **Elementparameter**. Wenn ein Panel am Rand eingeklappt ist, klicken Sie auf seinen seitlichen Tab und dann auf die Stecknadel in der Titelleiste, damit es geöffnet bleibt.

   ![Stecknadeln in den Diagrammpanels](../../../../images/designer-algorithm-creation-of-elements-13.png)

![Designer Algorithmische Erstellung von Würfeln 00](../../../../images/designer-algorithm-creation-of-elements-00.png)

3. Das Wesen der Strategie mit gleitendem Durchschnitt (SMA) ist wie folgt:

- Es gibt zwei gleitende Durchschnitte mit unterschiedlichen Berechnungsperioden, einen langen SMA und einen kurzen SMA. Im Beispiel heißt der Würfel [Indikator](elements/common/indicator.md) für den langen SMA **Langer SMA** mit einer Periode von 80 Kerzen; der kurze SMA heißt **Kurzer SMA** mit einer Periode von 10 Kerzen.
- Wenn der kurze gleitende Durchschnitt den langen von unten nach oben kreuzt, wird eine Long-Position eröffnet.
- Wenn der kurze gleitende Durchschnitt den langen von oben nach unten kreuzt, wird eine Short-Position eröffnet.
- Wenn zum Zeitpunkt des Signals zum Eröffnen einer Position eine entgegengesetzte Position vorhanden ist, wird die Position gedreht.

4. Für alle Strategien benötigen Sie ein Instrument und ein Portfolio, die für Trades verwendet werden. Sie sollten diese aus dem Panel **Elemente-Palette** in das Panel **Designer** hinzufügen. Im Beispiel heißt der Würfel [Variable](elements/data_sources/variable.md) mit dem Typ **Handelsinstrument** Instrument, und der Würfel [Variable](elements/data_sources/variable.md) mit dem Typ **Portfolio** heißt Portfolio. Bei den Würfeln Instrument und Portfolio ist das Kontrollkästchen **Parameter** standardmäßig gesetzt — es befindet sich in den erweiterten Einstellungen des Würfels (Link **Erweiterte Einstellungen** im Panel **Elementparameter**). Wenn das Kontrollkästchen aktiviert ist, übernimmt der Würfel den Wert aus den Strategieeinstellungen. Wenn Sie das Kontrollkästchen nicht aktivieren, müssen Sie die Werte für Instrument und Portfolio manuell eingeben. Wenn Sie das Feld **Wert** des Würfels [Variable](elements/data_sources/variable.md) leer lassen und das Kontrollkästchen für Parameter nicht setzen, gibt die Strategie während des Tests einen Fehler wegen des nicht gesetzten Werts des Würfels [Variable](elements/data_sources/variable.md) aus.

![Designer Algorithmische Erstellung von Würfeln 01](../../../../images/designer-algorithm-creation-of-elements-01.png)

Wenn Sie in der Strategie mehrere Instrumente oder Portfolios verwenden müssen, deaktivieren Sie für jeden Würfel das Kontrollkästchen **Parameter** und setzen Sie den Wert des Instruments oder Portfolios.

![Designer Algorithmische Erstellung von Würfeln 02](../../../../images/designer-algorithm-creation-of-elements-02.png)

![Designer Algorithmische Erstellung von Würfeln 03](../../../../images/designer-algorithm-creation-of-elements-03.png)

5. Nach dem Hinzufügen von Instrument und Portfolio fügen Sie zwei Würfel [Indikator](elements/common/indicator.md) hinzu, wählen den SMA-Typ aus, geben dem ersten den Namen **Langer SMA** und setzen die Periode auf 80 Kerzen, geben dem zweiten den Namen **Kurzer SMA** und setzen die Periode auf 10 Kerzen.

![Designer Algorithmische Erstellung von Würfeln 04](../../../../images/designer-algorithm-creation-of-elements-04.png)

6. Damit die Indikatoren funktionieren, übergeben Sie ihnen eine Kerzenserie. Erstellen Sie dazu den Würfel [Kerzen](elements/data_sources/candles.md). Im Beispiel werden nur vollständig gebildete Kerzen mit einem Zeitrahmen von 5 Minuten verwendet.

![Designer Algorithmische Erstellung von Würfeln 05](../../../../images/designer-algorithm-creation-of-elements-05.png)

7. Nach dem Hinzufügen der Indikatoren müssen Sie zwei Würfel hinzufügen, die die Kreuzungen der Indikatoren bestimmen. Dies sind die Würfel [Kreuzung](elements/common/crossing.md) aus den zusammengesetzten Elementen. Der erste Würfel heißt **Kreuzung nach oben**. Er bestimmt die Kreuzung von unten nach oben. Der Indikator **Kurzer SMA** wird an den oberen Eingang des Würfels übergeben, der Indikator **Langer SMA** an den unteren Eingang. Der Operator CurrComparison wird auf einen größeren Wert gesetzt, der Operator PrevComparison auf kleiner oder gleich. Der zweite Würfel heißt **Kreuzung nach unten** und bestimmt die Kreuzung von oben nach unten. Der Indikator **Kurzer SMA** wird an den oberen Eingang des Würfels übergeben, der Indikator **Langer SMA** an den unteren Eingang. Der Operator CurrComparison wird auf einen kleineren Wert gesetzt, der Operator PrevComparison auf größer oder gleich.

![Designer Algorithmische Erstellung von Würfeln 06](../../../../images/designer-algorithm-creation-of-elements-06.png)

8. Fügen Sie [Chart](elements/common/chart.md) hinzu, um Kerzen, Indikatoren und Trades visuell anzuzeigen. Fügen Sie dem [Chart](elements/common/chart.md) Anzeigeelemente für Kerzen, zwei Indikatoren und Trades hinzu.

![Designer Algorithmische Erstellung von Würfeln 07](../../../../images/designer-algorithm-creation-of-elements-07.png)

9. Als Quelle der Trades für die Anzeige im Chart wird der Würfel **Ausführungen** der Strategie verwendet. Im Beispiel heißt er **Trades nach Strategie**.

![Designer Algorithmische Erstellung von Würfeln 08](../../../../images/designer-algorithm-creation-of-elements-08.png)

10. Um eine Position zu eröffnen, fügen Sie zwei Würfel [Orderregistrierung](elements/orders/register.md) hinzu. Der erste Würfel ist für den Kauf per Market-Order vorgesehen. An den Eingang dieses Würfels werden übergeben: **Handelsinstrument**, das Signal zum Eröffnen einer Position aus dem Würfel **Kreuzung nach oben**, **Portfolio** und das Ordervolumen. Der zweite Würfel ist für den Verkauf per Market-Order vorgesehen. An den Eingang dieses Würfels werden übergeben: **Handelsinstrument**, das Signal zum Eröffnen einer Position aus dem Würfel **Kreuzung nach unten**, **Portfolio** und das Ordervolumen.

![Designer Algorithmische Erstellung von Würfeln 09](../../../../images/designer-algorithm-creation-of-elements-09.png)

11. Durch Verbinden der oben genannten Elemente mit Linien ([Linien](lines.md)) entsteht ein Schema, das die aktuelle Position der Strategie noch nicht berücksichtigt. In diesem Zustand sammelt es eine übermäßige Anzahl von Lots an.

![Designer Algorithmische Erstellung von Würfeln 10](../../../../images/designer-algorithm-creation-of-elements-10.png)

Zur Positionskontrolle müssen Sie den Würfel [Position](elements/positions/current.md) hinzufügen, an dessen Eingang **Handelsinstrument** und **Portfolio** übergeben werden.

![Designer Algorithmische Erstellung von Würfeln 11](../../../../images/designer-algorithm-creation-of-elements-11.png)

Zur Verarbeitung der aktuellen Position können Sie das fertige Schema verwenden, das unter [Aktuelle Position abrufen](schema_samples/get_current_position.md) beschrieben ist. Dieses Schema bestimmt den tatsächlichen Wert des erforderlichen Ordervolumens. Wenn die Position gedreht werden muss, gibt es den doppelten Portfoliowert zurück.

12. Als Ergebnis sieht die fertige Strategie so aus:

![Designer Algorithmische Erstellung von Würfeln 12](../../../../images/designer-algorithm-creation-of-elements-12.png)

## Eine Position mit einem Signal schließen oder umkehren

Beibehalten Sie die Signalquelle unverändert und führen Sie zwei Rücktests mit einer null Anfangsposition durch. Öffnen Sie eine lange Position von einem Einheit. Wenn das nächste umgekehrte Signal auftritt, vergleichen Sie die beiden Bedingungen des Blocks [Modifiziere Position](elements/positions/modify.md).

| Bedingung | Verkaufsvolume | Neue Position |
|---|---:|---:|
| Schließen | 1 | 0 |
| Umkehren | 2 | −1 |

Beim Umkehrverlauf von +2 auf -2 beträgt der Verkaufsvolume 4. Um dies zu überprüfen, nehmen Sie die tatsächlich ausgeführte Position. Vor dem Wiedereintritt prüfen Sie [aktive Orders](elements/positions/current.md).

![Bedingung für die Positionsänderung in den Ordereinstellungen](../../../../images/designer-exit-condition.png)

## Empfohlene Inhalte

[Zusammengesetzte Elemente](composite_elements.md)
