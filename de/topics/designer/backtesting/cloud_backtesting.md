# Cloud-Tests

## Bevor eine Cloud-Aufgabe eingereicht wird

Führen Sie zunächst einen kurzen Rücktest lokal aus. Aktivieren Sie die Cloud-Ausführung. Der lokale Pfad und der Speicherformat bestimmen die Datenquelle nicht mehr. Melden Sie sich an, geben Sie im Cloud-Katalog mindestens drei Zeichen wie `SBER` ein und überprüfen Sie den Handelsplatz. Ein Instrument in Ihrer lokalen Datenbank kann in der Cloud keine Daten haben.

Wenn das Programm Sie auf Anmelden oder die Bestätigung des Instruments fragt, wurde die Berechnung noch nicht gesendet. Bevor Sie bestätigen, prüfen Sie bitte die Daten, Parameter und Dienstbedingungen. Der Status des angenommenen Auftrags finden Sie auf der **Cloud**-Registerkarte.

![Cloud-Test im Menüband](../../../images/designer-cloud-toggle.png)

Um Strategien in der Cloud zu testen, müssen Sie zunächst alle gewünschten Instrumente finden. Öffnen Sie dazu im **Designer** im Tab **Cloud** das Suchfenster für Instrumente, die für Tests verfügbar sind:

![Cloud-Tests 01](../../../images/designer-backtest-cloud-01.png)

Wenn Sie den Namen des Instruments in das Suchfeld eingeben und auf **Suche** klicken oder **Eingabetaste** drücken, gibt der StockSharp-Server passende Suchergebnisse zurück. Rechts neben den Instrumentnamen werden außerdem die Datumsbereiche der historischen Daten angezeigt.

Dieser Vorgang muss für jedes neue Instrument nur einmal durchgeführt werden. Danach werden die gefundenen Instrumente lokal auf der Festplatte gespeichert und beim Neustart des **Designer** bereits aus dem lokalen Speicher geladen. Dieser Schritt ist erforderlich, weil beim Starten der Strategie ein Instrument angegeben werden muss, ebenso wie bei der direkten Angabe von Instrumenten im Block [Variable](../strategies/using_visual_designer/elements/data_sources/variable.md).

Danach müssen Sie zur Strategie zurückkehren und im Tab **Rücktest** die Cloud-Option aktivieren:

![Cloud-Tests 00](../../../images/designer-backtest-cloud-00.png)

Beim Start des Tests wird die Strategie an die StockSharp-Cloud gesendet, statt lokal getestet zu werden:

![Cloud-Tests 02](../../../images/designer-backtest-cloud-02.png)

Nach Abschluss der Tests wird der Bericht mit den Ergebnissen im Tab der wartenden Aufgaben angezeigt:

![Cloud-Tests 03](../../../images/designer-backtest-cloud-03.png)

Wenn Sie die Historie der Cloud-Tests sowie die aktuell aktiven Aufgaben anzeigen möchten, öffnen Sie im Tab **Cloud** das Panel **Aufgaben**:

![Cloud-Tests 04](../../../images/designer-backtest-cloud-04.png)
