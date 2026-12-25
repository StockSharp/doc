# Strategie auf Binance Futures Demo starten

Das Schema `Sample candles` zeigt Fünf-Minuten-Kerzen für BTCUSDT von Binance Futures Demo. Damit können Sie die Verbindung, den Start der Strategie, das Chart und das Stoppen prüfen.

1. Fügen Sie in den [Verbindungseinstellungen](../connections_settings.md) [Binance](../../api/connectors/crypto_exchanges/binance.md) hinzu. Aktivieren Sie den Demomodus, wählen Sie den Bereich Futures, geben Sie API-Schlüssel und Secret des Demokontos ein und stellen Sie die Verbindung her.
2. Klicken Sie im Ordner **Backtest** mit der rechten Maustaste auf `Sample candles` und wählen Sie **Live**. Designer öffnet die Handelskopie in einem neuen Tab.

   ![Befehl Live im Kontextmenü der Beispielstrategie](../../../images/designer-example-of-live-trading-00.png)

3. Wählen Sie im Menüband auf dem Tab **Live** unter **Portfolio** das Demokonto und unter **Instrument** BTCUSDT aus.

   ![Menüband Live mit BTCUSDT und der Schaltfläche Start](../../../images/designer-example-of-live-trading-01.png)

4. Klicken Sie auf **Start** und öffnen Sie **Chart**. Designer lädt Fünf-Minuten-Kerzen für BTCUSDT von der Handelsplattform.

   ![Fünf-Minuten-Kerzen für BTCUSDT im Strategiechart](../../../images/designer-example-of-live-trading-02.png)

5. Drehen Sie das Mausrad über dem Chart, um einen Teil der Kurshistorie zu vergrößern.

   ![Vergrößerter Ausschnitt im Chart der laufenden Strategie](../../../images/designer-example-of-live-trading-03.png)

6. Klicken Sie auf **Stoppen**. Sobald die Strategie angehalten ist, steht **Start** wieder zur Verfügung.

   ![Beispielstrategie nach dem Stoppen](../../../images/designer-example-of-live-trading-04.png)

## Prüfen Sie den Datendurchgang nach einem Neustart

Das Beispiel verwendet `BTCUSDT@BNBFT`. Warten Sie auf das Aktualisieren der aktuellen fünfminütigen Kerze. Für eine zweite Überprüfung lassen Sie das Diagramm offen und starten Sie die Strategie erneut vom [Strategie-Dashboard](strategies_dashboard.md). Die Zeitstempel und Werte der Kerze zeigen an, wann der Stream wieder aufgenommen wird. Das Diagramm sollte weder Aufträge einreichen noch die Position ändern. Sobald Sie fertig sind, beenden Sie die Strategie und trennen dann die Verbindung.

## Siehe auch

[Oberfläche für den Live-Handel](user_interface.md)
