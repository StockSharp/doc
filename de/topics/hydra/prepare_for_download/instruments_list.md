# Instrumentenliste

Für eine Reihe von Quellen ist es möglich, Einstellungen für das Herunterladen der erforderlichen Instrumente vorzunehmen.

Betrachten wir als Beispiel das Herunterladen von Instrumenten aus der Quelle **ByBit**:

1. Klicken Sie auf **Instrumente herunterladen**. Standardmäßig ist der Eintrag **Alle** markiert - es werden alle Instrumente der Quelle heruntergeladen.![Hydra Instrumentenauswahl](../../../images/hydra-choose-security.png)
2. Entfernen Sie die Markierung **Alle** und markieren Sie **Zusatzbedingungen**. Danach wird eine Liste erweiterter Einstellungen für das herunterzuladende Instrument geöffnet; die Markierung **Allgemein** stellt die kurze Liste wieder her.![Hydra Instrumentenauswahl 00](../../../images/hydra-choose-security-00.png)
3. Es sollen die Instrumente heruntergeladen werden, deren Code BTC enthält. Dazu geben wir BTC im Feld **Code** an und klicken auf **OK**.![Hydra Instrumentenauswahl 01](../../../images/hydra-choose-security-01.png)

   Danach lädt das Programm [Hydra](../../hydra.md) alle Instrumente herunter, die den angegebenen Parametern entsprechen, und meldet, wie viele davon neu sind. ![Hydra Instrumentenauswahl 02](../../../images/hydra-choose-security-02.png)![Hydra Instrumentenauswahl 03](../../../images/hydra-choose-security-03.png)

Die Einstellung ermöglicht dem Benutzer, verschiedene Parameter für das herunterzuladende Instrument auszuwählen.

So kann der Benutzer zum Beispiel Folgendes auswählen:

- **Preis- und Volumenschritt**
- **Minimales und maximales Volumen**
- **Externe ID** ![Hydra Instrumentenauswahl 04](../../../images/hydra-choose-security-04.png)
- Für Optionen können der **Basiswert** und der **Asset-Typ** (Typ des zugrunde liegenden Instruments) festgelegt werden. ![Hydra Instrumentenauswahl 05](../../../images/hydra-choose-security-05.png)

## Wie eine Paar auf dem gewünschten Markt auszuwählen

Im Instrument-Wähler zeigt die linke Tabelle die verfügbaren Instrumente und die rechte Tabelle enthält Ihre Auswahl für diese Aufgabe. Geben Sie ein Symbol oberhalb der linken Tabelle ein, um die lokale Katalogliste zu filtern. Die **Nur**-Kontrollkästchen mit dem Quellennamen beschränkt die Liste weiter. Wenn keine Übereinstimmungen vorhanden sind, deaktivieren Sie das Kontrollkästchen und überprüfen Sie den Handelsplatz.

1. Wenn das Instrument noch nicht in der Referenzliste enthalten ist, klicken Sie auf **Herunterladen**. Um einen bestimmten Code anzufordern, deaktivieren Sie **Alle** und legen Sie eine Suchbedingung bei der Quelle fest.
2. Nach Abschluss der Suche vergleichen Sie **Code**, **Börsensegment** und **Typ**. Im Beispiel von Binance stimmt der Code zwischen dem Spot-Paar `BTCUSDT@BNB` und dem Futures-Paar `BTCUSDT@BNBFT`.
3. Verschieben Sie die erforderliche Zeile rechts mit der rechten Pfeiltaste. Prüfen Sie die rechte Tabelle und klicken Sie auf **OK**. Die Aktualisierung des Referenzbuchs fügt das Instrument nicht automatisch zur Aufgabe hinzu.

![Rechts ausgewähltes Spot-Paar BTCUSDT am Handelsplatz BNB](../../../images/hydra-pick-one-market.png)

Nach dem Zurückkehren zur Aufgabe werden der Datentyp und der Zeitraum für die hinzugefügte Zeile festgelegt. Wenn mehrere Zeilen ausgewählt sind, werden die Parameter sofort auf alle von ihnen angewendet.

**Sehen Sie sich das [Video-Tutorial](../videos/instruments_downloading.md) an**
