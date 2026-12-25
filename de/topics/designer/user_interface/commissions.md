# Kommissionen

Im Panel [Rücktest-Einstellungen](components/backtesting_settings.md) können Sie die Einstellungen zur Provisionsüberwachung festlegen.

Im Fenster **Provisionen** sollten Sie den Provisionstyp auswählen, den Provisionswert festlegen und die Bedingung angeben, unter der die Provision berechnet wird.

![Designer Provisionsregel](../../../images/designer-commission-rule.png)

### Liste der Provisionstypen

Liste der Provisionstypen

- **Aufträge (Anzahl)** - die Provision für die Anzahl der Orders.
- **Auftrag** - die Provision für die Order.
- **Auftrag (Volumen)** - die Provision für das Volumen in der Order.
- **Ausführung (Anzahl)** - die Provision für die Anzahl der Trades.
- **Ausführung (Preis)** - die Provision für den Trade-Preis.
- **Ausführung** - die Provision für den Trade.
- **Ausführung (Volumen)** - die Provision für das Volumen in der Order.
- **Handelsinstrument** - die Instrumentenprovision.
- **Instrument (Typ)** - die Provision für den Instrumententyp.
- **Umsatz** - die Provision für den Umsatz.
- **Börsenplatz** - die Börsenplatz-Provision.

## Pro Handel oder pro Volumeneinheit

In den erweiterten Emulatoren-Einstellungen öffnen Sie **Provision**. Führen Sie drei Rücktests mit einem einzigen Buy-Order von einem Volumen von 3 durch. Zuerst entfernen Sie die Gebühren, dann wählen Sie **Trade**, dann ersetzen Sie diese Regel durch **Tradevolumen**. Legen Sie beide Regeln auf einen absoluten Wert von 2 und eine Mindestmenge von 0 fest.

| Regel | Provision | Netter Ergebnis bei 2,94 P/L |
|---|---:|---:|
| Nr. | 0 | 2,94 |
| Pro Ausführung | 2 | 0,94 |
| pro Einheit | 6 | -3,06 |

In diesem Beispiel bleibt die Position offen. Falls das Ergebnis abweicht, prüfen Sie, ob beide Regeln gleichzeitig aktiv sind, und vergleichen Sie die Anzahl der Ausführungen.

![Provisionsregel im Simulator auswählen](../../../images/designer-trade-fee.png)
