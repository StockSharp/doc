# Handel erlaubt

![Handel erlaubt Bildschirmfoto](../../../../../../images/designer-tradealloweddiagramelement-00.png)

Dieser Block wird verwendet, um zu prüfen, ob der Handel aktuell erlaubt ist. Die folgenden Bedingungen werden geprüft:

- Alle Strategie-Abonnements für Marktdaten müssen sich im Zustand [Online](../../../../../api/market_data/subscriptions.md) befinden (Empfang von Echtzeitdaten).
- Alle Indikatoren müssen [gebildet](../../../../../api/indicators.md) sein.
- Die Strategie sollte im vollständigen Handelmodus funktionieren.
- Im [Handelsmodus](../../../../live_execution/user_interface.md) muss die Zeit des Eintrittsevents nicht früher sein als die Startzeit der Strategie. Ein Ereignis mit gleicher Timestamp ist erlaubt.

### Eingehende Anschlüsse


- **Auslöser** - das Signal, das bestimmt, wann die Prüfung ausgeführt werden soll.

### Ausgehende Anschlüsse


- **Markierung** - ein Flag, das bestimmt, ob die Handelssitzung aktiv ist.

## Bereitschaft und Planung

Verbinden Sie **Arbeitszeit** und **Ist der Handel erlaubt?** mit verschiedenen Eingängen von **UND**. Vergleichen Sie das Ergebnis auf den ersten Kerzen, während die SMA berechnet wird. Wenn die Prüfung durch die Kerze selbst ausgelöst wird, kann sie vor der Aktualisierung des gleitenden Mittelwerts bestehen. Aktivieren Sie ein Signal am Ausgang des gleitenden Mittelwerts und wiederholen Sie den Test. Ein positives Ergebnis weist darauf hin, dass die Strategie zum Zeitpunkt der Prüfung bereit ist, jedoch allein nicht die Aufgabe der Order bestätigt.

![Getrennte Prüfungen von Handelszeit und Strategiebereitschaft](../../../../../../images/designer-trading-readiness.png)

## Siehe auch

[Aktuelle Zeit](current_time.md)
