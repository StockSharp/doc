# Strategien aus dem Designer ausführen

[Shell](../shell.md) kann Strategien ausführen, die im [Designer](../designer.md) erstellt und über den [Export](../designer/export_import/export.md) ausgegeben wurden. Code muss dafür nicht geschrieben werden: Das Schema wird von derselben Engine ausgeführt wie im Designer.

## Import

Zuerst öffnen Sie [Emulation](user_interface/emulation.md), klicken Sie auf das grüne **+** im oberen Panel und wählen Sie im Fenster **Importieren** **Vorlagen** aus.

![Shell-Vorlagen mit ausgewähltem C# und Strategy.cs](../../images/shell-code-templates.png)

Wählen Sie die Datei eines aus dem Designer exportierten Schemas aus. Es erscheint in der Liste neben den mitgelieferten Strategien unter dem Namen, den es im Designer hatte. Neben der Liste wird angezeigt, wie der Import ausgegangen ist: Das Schema ist importiert, der Import ist abgebrochen, oder der Import ist mit Angabe des Grundes fehlgeschlagen.

![Aus Designer importiertes Diagramm mit zwei Durchschnitten neben den integrierten Strategien](../../images/shell-designer-import-00.png)

Importierte Diagramme werden im Shell-Datenspeicher verarbeitet und bleiben nach dem Neustart in der Liste. Um ein Diagramm erneut auszuführen, wählen Sie das bereits hinzugefügte Diagramm aus.

Wenn nach dem Wiederimport angegeben wird, dass die Strategie bereits registriert ist, klicken Sie auf die bestehende Zeile doppelt. Im Falle eines Ladefehlers lesen Sie die vollständige Fehlermeldung. Für benutzerdefinierte Blöcke und zusammengesetzte Elemente überprüfen Sie, ob ihre Typen und Abhängigkeiten der empfangenden Assembly verfügbar sind. Es ist bequem, den Import auf einem sauberen Profil durchzuführen, in dem Ihre alten Vorlagen nicht vorhanden sind.

## Start

Starten Sie das Diagramm wie eine integrierte Strategie. Wählen Sie es aus und klicken Sie auf **OK**. Legen Sie auf der Registerkarte **Parameter** Instrument, Portfolio, Volumen und Diagrammparameter fest. Klicken Sie auf **Start**.

Im Bereich [Emulation](user_interface/emulation.md) wird das Schema auf historischen Daten durchlaufen und liefert dieselbe Statistik, dasselbe Chart und dieselben Listen von Orders und Trades wie jede andere Strategie.

## Beispiel für die Überprüfung

Im Beispiel für `Designer_Sma` werden `BTCUSDT@BNBFT`, das Portfolio `backtest` und ein Volumen von 1 ausgewählt. Aus dem Diagramm werden fünf Minuten Kerzen und Perioden von 10 und 80 erhalten. Diese Werte unterscheiden sich von denen, die in der integrierten SMA-Strategie im [ersten Test](user_interface/emulation.md) verwendet werden.

Bevor eine Vergleichung durchgeführt wird, stellen Sie den gleichen Preisstep für das Instrument in beiden Programmen ein. Im vorliegenden Beispiel beträgt der Step 0,01. Speichern Sie die Parameter und öffnen sie erneut. Prüfen Sie zwei Felder: das Gesamt-**Volumen** und das Diagrammparameter `Vol`. Beide sollten weiterhin 1 betragen.

![Diagrammvolumen eins und entsprechende Ausführungen](../../images/shell-scheme-volume.png)

Öffnen Sie **Eigene Trades** und vergleichen Sie die ersten Ausführungen mit dem ursprünglichen Diagramm. Im Screenshot ist die Uhrzeit in Moskauer Zeit. Der erste Kauf um 21:21 entspricht 18:21 UTC.

| UTC-Zeit | Handel | Preis | Volumen im Designer | Volumen in Shell |
| --- | --- | ---: | ---: | ---: |
| 01.03.2024 18:21 | Kauf | 61 990,60 | 1 | 1 |
| 02.03.2024 00:26 | Verkauf | 62 396,78 | 1 | 1 |

Vergleichen Sie den gleichen Zeitraum. Von dem 1. März bis 00:00 UTC am 31. März im Original-Diagramm und in zwei Shell-Ausführungen stimmen alle 180 Trades hinsichtlich Zeit, Richtung, Preis und Volumen überein. Wenn im Designer der gesamte 31. März aktiviert ist, erscheinen fünf zusätzliche Trades am Ende der Liste.

Falls Abweichungen auftreten, lassen Sie die Strategie im Emulationsmodus bleiben. Wenn das alte Profil bereits einen Volumenwert von 10 enthält, obwohl der Diagramm-Autor einen Wert von 1 angegeben hat, korrigieren Sie diesen entsprechend dem ursprünglichen Diagramm und führen Sie den Test erneut aus. Die Anzahl der Handelsvorgänge bei unterschiedlichen Volumina kann übereinstimmen.

## Empfohlene Inhalte

[Strategie erstellen](create_strategy.md)

[Echtzeit](user_interface/real_time.md)
