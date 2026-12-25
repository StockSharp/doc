# Kerzen

![Designer Kerzen 00](../../../../../../images/designer-candles-00.png)

Dieser Block wird verwendet, um Kerzen für ein angegebenes Instrument zu bilden.

### Eingehende Anschlüsse

- **Handelsinstrument** – das Instrument, für das die Kerzen mit den angegebenen Parametern gebildet werden sollen.

### Ausgehende Anschlüsse

- **Kerzen** – die gebildeten Kerzen.

### Parameter

- **Serie** – der Typ der Kerzenserie und die Parameter für den angegebenen Typ;
- **Nur abgeschlossene** – nur vollständig gebildete Kerzen oder jede Änderung an den Ausgang weitergeben;
- **Kleinerer Zeitrahmen** – Kerzen aus einem kleineren Zeitrahmen bilden;
- **Bei Signal abonnieren** – Daten erst nach Empfang eines Auslösers abonnieren.

## Warum könnte die letzte Kerze fehlen?

In einer kurzen Geschichte deaktivieren Sie das Flag **Nur gebildet** und führen den Test erneut aus. Vergleichen Sie die Öffnungszeit und das Volumen der letzten Kerze mit dem Ergebnis, wenn das Flag aktiviert ist. Die Arbeitskerze kann während des Zeitintervalls mehrmals wechseln. Eine neue Aktualisierung derselben Kerze darf nicht als eine weitere endgültige Kerze betrachtet werden. Siehe [Kerze aus Ticks konstruieren](../../../../videos/candles_build_ticks.md).

## Siehe auch

[Level 1](level_1.md)
