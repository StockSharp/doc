# Instrumente-Verbindungen zuordnen

Dasselbe Instrument kann in verschiedenen Handelssystemen unterschiedlich bezeichnet werden. Sie können das Instrument und die Verbindungen zuordnen, über die dieses Instrument gehandelt wird, und festlegen, wie es im externen Handelssystem identifiziert wird.

Dadurch können Sie die empfangenen Daten organisieren und die Speicherung vereinfachen. Tatsächlich werden alle eingehenden Daten aus verschiedenen Quellen an einem Ort konsolidiert, und zwar nicht nach dem Quellnamen, sondern nach dem Instrumentennamen.

Dies ist auch nützlich, wenn dasselbe Instrument auf verschiedenen Handelsplätzen oder über unterschiedliche Verbindungen (oder Broker) gehandelt wird. Außerdem können Daten über eine Verbindung empfangen und Trades über eine andere Verbindung ausgeführt werden.

Um Instrumente und Verbindungen zuzuordnen, gehen Sie wie folgt vor:

1. Öffnen Sie in der Symbolleiste **Instrumente**. Klicken Sie im geöffneten Bereich auf **Zuordnungen**.

   ![Zuordnungen im Bereich Instrumente](../../../images/hydra-security-mappings-open.png)

2. Wählen Sie den Adapter aus der Liste aus, zum Beispiel **ByBit**.

   ![Adapterauswahl für die Instrumentzuordnung](../../../images/hydra-security-mappings-selector.png)

3. Klicken Sie auf **+**. Tragen Sie in **Instrumentencode** und **Börsensegmentcode** die StockSharp-Kennung ein. Geben Sie in **Code im Adapter** und **Börsensegmentcode im Adapter** die Kennung für die ausgewählte Verbindung ein. Im Beispiel wird `BTC-USD@CRYPTO` dem ByBit-Instrument `BTCUSDT@BBITLIN` zugeordnet.
4. Klicken Sie auf **Speichern**. Wiederholen Sie den Vorgang für jede weitere Verbindung.

   ![Ausgefüllte Instrumentzuordnung für ByBit](../../../images/hydra-security-mappings-example.png)

Für Zuordnungen zum **Hydra-Server** öffnen Sie **Marktdaten** → **Instrumente und Verbindungen**.

![Instrumentzuordnungen für den Hydra-Server](../../../images/designer-security-mapping-01-00.png)
