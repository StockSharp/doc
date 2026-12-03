# Risikomanagement

Öffnen Sie eine Strategie und wählen Sie auf der Registerkarte [**Backtest**](components/backtesting_settings.md) oder [**Live**](components/live_settings.md) die Schaltfläche **Risiken**. Stoppen Sie die Strategie, bevor Sie ihre Regeln bearbeiten. **OK** speichert die Regeln mit der Konfiguration. **Abbrechen** verwirft die Änderungen.

Im Fenster Risiken müssen Sie eine **Risikoregel** auswählen, die Auslösebedingung für die **Risikoregel** konfigurieren und die Aktion (Positionen schließen, Handel stoppen, Aufträge stornieren) festlegen, die ausgeführt wird, wenn die Bedingung der **Risikoregel** eintritt.

Sie können mehrere Risikoregeln desselben Typs mit unterschiedlichen Aktionen konfigurieren. Die Strategie führt für jede geprüfte Nachricht die Aktion der ersten passenden Regel in der gespeicherten Liste aus. Im Beispiel unten greift bei einem Ordervolumen von mindestens 20 die erste Regel und storniert Orders.

![Designer Risikoregel](../../../images/designer-risk-rule.png)

### Liste der Risikoregeln

Liste der Risikoregeln

- **P/L** - eine Risikoregel, die die Höhe von Gewinn/Verlust überwacht.
- **Position** - eine Risikoregel, die die Positionsgröße überwacht.
- **Position (Zeit)** - eine Risikoregel, die die Lebensdauer einer Position überwacht.
- **Provision** - eine Risikoregel, die die Höhe der Kommission überwacht.
- **Kursabweichung** - eine Risikoregel, die die Höhe des Slippage überwacht.
- **Auftragspreis** - eine Risikoregel, die den Preis einer Order überwacht.
- **Auftragsvolumen** - eine Risikoregel, die das Volumen einer Order überwacht.
- **Auftrag (Frequenz)** - eine Risikoregel, die die Häufigkeit der Orderplatzierung überwacht.
- **Fehler bei Registrierung/Stornierung der Order** - eine Risikoregel, die die Anzahl der Fehler bei Registrierung/Stornierung von Orders überwacht.
- **Ausführungspreis** - eine Risikoregel, die den Preis eines Trades überwacht.
- **Ausführung (Volumen)** - eine Risikoregel, die das Volumen eines Trades überwacht.
- **Ausführung (Frequenz)** - eine Risikoregel, die die Häufigkeit der Ausführung von Trades überwacht.
- **Fehler** - eine Risikoregel, die die Anzahl beliebiger Fehler überwacht.
