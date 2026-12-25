# Code-Editor und Debugger

Warum hat die Strategie bei einer bestimmten Kerze keine Position eröffnet? Im Desktop-Designer (Avalonia) können Sie den lokalen Test mit historischen Daten anhalten und die Indikatorwerte zum Zeitpunkt der Entscheidung prüfen. Der Debugger unterstützt Strategien in C#, F# und Python.

## Ein Signal mit zwei gleitenden Durchschnitten prüfen

1. Öffnen Sie unter **Backtest** das C#-Beispiel `SmaStrategy`. Der kurze Durchschnitt umfasst standardmäßig 30 Kerzen, der lange 80.

2. Wählen Sie für den Test einen lokalen Speicher, das Datenformat, ein Instrument und einen Zeitraum mit historischen Daten. Prüfen Sie das Intervall in `CandleType`. Voreingestellt sind Minutenkerzen.

3. Suchen Sie im Quellcode die Methode `OnProcess`. Setzen Sie den Cursor in die folgende Zeile und drücken Sie **F9** oder klicken Sie links neben die Zeilennummer.

   ```csharp
   var isShortLessThenLong = shortValue < longValue;
   ```

4. Klicken Sie in den Editor und drücken Sie **F5**. Sobald die Strategie eine abgeschlossene Kerze verarbeitet, hält sie vor dem Vergleich an. Rechts sehen Sie die Aufrufliste und lokale Variablen.

5. Markieren Sie `shortValue < longValue` und drücken Sie **Ctrl+Alt+Q**. In der Überwachung sehen Sie das Ergebnis. Geben Sie auch `shortValue` und `longValue` einzeln ein und bestätigen Sie jeden Ausdruck mit **Enter**.

6. Drücken Sie **F10**. Die Variable `isShortLessThenLong` enthält jetzt das Ergebnis. Mit **F5** setzen Sie den Lauf bis zum nächsten Halt fort.

`true` bedeutet, dass der kurze Durchschnitt unter dem langen liegt. Für das Signal zählt, ob sich das Ergebnis seit der letzten Kerze geändert hat. Beim ersten Aufruf speichert die Strategie den Wert. Bleibt er gleich, löst diese Regel keine neue Order aus.

## Nur bei bestimmten Kerzen anhalten

Drücken Sie in der Vergleichszeile **Shift+F9** und geben Sie `shortValue < longValue` ein. Die Ausführung hält nur an, wenn der kurze Durchschnitt unter dem langen liegt. Um die Kreuzung selbst zu untersuchen, setzen Sie einen Haltepunkt in `else if (_isShortLessThenLong != isShortLessThenLong)` auf die Zeile mit der Berechnung von `direction`.

Zum Nachvollziehen eignen sich die Minutenkerzen von `BTCUSDT@BNBFT` vom 1. bis 4. März 2024. In unserem Lauf lag `shortValue` bei `61509.01` und `longValue` bei `61512.90875`. Zeigen Sie mit der Maus auf `<`, um `true` zu sehen.

![Haltepunkt am Vergleich mit beiden Mittelwerten und dem Ergebnis des Ausdrucks](../../../../images/designer-watch-sma-expression.png)

![Designer hält am Vergleich an. Die Überwachung zeigt beide Durchschnitte und das Ergebnis.](../../../../images/designer-code-debugger.png)

Die **Überwachung** zeigt für jeden Ausdruck den Wert und den Typ an. Wenn sich ein Wert ändert, wird die Zeile hervorgehoben. Bewegen Sie den Mauszeiger über den neuen Wert, um den vorherigen zu sehen.

Doppelklicken Sie unter **Lokale Variablen** auf eine Zeile, um sie der **Überwachung** hinzuzufügen. Dort bearbeiten Sie mit **F2** den Ausdruck, kopieren mit **Ctrl+C** den Wert und entfernen mit **Delete** die Zeile.

Gehen Sie mit **F5** bis zur Zeile, die `direction` berechnet. Drücken Sie **F10** und prüfen Sie, ob `direction` nun `Sell` enthält.

Ein roter Kreis markiert einen Haltepunkt. Ein weißer Punkt darin kennzeichnet eine Bedingung. Ein leerer Kreis während der Ausführung bedeutet, dass sich der Haltepunkt keinem ausführbaren Code zuordnen lässt. Verschieben Sie ihn von einer Leerzeile oder einem Kommentar auf eine Anweisung. Mit **F9** entfernen Sie ihn wieder.

## Tastenkürzel des Debuggers

Klicken Sie zuerst in den Editor. Hat ein anderes Fenster im Designer den Fokus, kann **F5** einen regulären Test mit historischen Daten starten. Während des Debuggens ist der Quellcode schreibgeschützt.

| Tastenkürzel | Aktion |
| --- | --- |
| **F9** | Haltepunkt setzen oder entfernen |
| **Shift+F9** | Bedingung für den Haltepunkt festlegen |
| **Ctrl+Alt+Q** | Überwachung öffnen und markierten Ausdruck hinzufügen |
| **F5** | Starten oder bis zum nächsten Halt fortsetzen |
| **F10** | Aufruf in einem Schritt ausführen |
| **F11** | In den Aufruf springen |
| **Shift+F11** | Aktuelle Methode verlassen |
| **Shift+F5** | Debuggen beenden |
| **Ctrl+Shift+F5** | Debuggen neu starten |

## Code bearbeiten

| Tastenkürzel | Aktion |
| --- | --- |
| **Ctrl+G** | Zu einer Zeilennummer springen |
| **Ctrl+Space** | Vervollständigungen anzeigen |
| **Ctrl+Shift+Space** | Parameter anzeigen |
| **F12 / Ctrl+Klick** | Zur Definition wechseln |
| **Shift+F12** | Verwendungen suchen |
| **F2** | Umbenennung in der Vorschau prüfen |
| **Ctrl+.** | Korrekturen anzeigen |
| **Shift+Alt+F** | Dokument formatieren |
| **Ctrl+Shift+P** | Befehlspalette öffnen |
| **Ctrl+Mausrad** | Schriftgröße ändern |
| **Ctrl+0** | Schriftgröße zurücksetzen |

Geben Sie in C# `foreach` ein und drücken Sie zweimal **Tab**, um eine Schleife einzufügen. Mit **Tab** wechseln Sie zwischen den Feldern. Die schließende Klammer `}` formatiert den Block. Vorschläge und Korrekturen hängen von der Sprache ab.

## Wenn die Ausführung nicht anhält

Prüfen Sie die **Fehlerliste**. Ein Doppelklick auf einen Fehler führt zur Zeile. Prüfen Sie den lokalen Ausführungsmodus, das Start- und Enddatum sowie den Datentyp der gespeicherten Historie. Setzen Sie einen Haltepunkt auf die erste Anweisung in `OnStarted2`. Wird er erreicht, aber `OnProcess` nicht aufgerufen, prüfen Sie das Kerzenabonnement und den Zeitraum.

[Strategien in Shell debuggen](../../../shell/create_strategy.md)
