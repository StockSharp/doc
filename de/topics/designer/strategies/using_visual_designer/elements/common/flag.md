# Flag

![Designer Flagge](../../../../../../images/designer-flag-00.png)

Die Komponente "Flag" wird verwendet, um ein binäres Flag zu verwalten, das auf Grundlage eingehender Signale gesetzt oder zurückgesetzt werden kann.

## Eingabeanschlüsse

- **Auslöser**: Akzeptiert jeden Wert außer `False`. Setzt das Flag beim Empfang des ersten passenden Werts. Wenn das Flag bereits gesetzt ist, werden nachfolgende Signale ignoriert, bis es zurückgesetzt wird.
- **Zurücksetzen**: Akzeptiert jeden Wert außer `False`. Setzt das Flag zurück, sodass es auf nachfolgende Auslöser reagieren kann.

## Ausgabeanschlüsse

- **Signal**: Gibt ein Signal aus, wenn das Flag gesetzt wird.

## Wie man eine Eintragung pro Sitzung erlaubt

Nach dem ersten Impuls behält das Flag seinen Zustand. Für die nächste Sitzung verbinden Sie einen separaten Reset-Zweig. Legen Sie das Resetintervall in [Handelszeiten](../time/working_time.md) fest. Leiten Sie das Ergebnis direkt an **Zurücksetzen** weiter und über logische Negation an **Auslöser**. Innerhalb des Resetintervalls ist ein Reset erlaubt, und die Initiation ist blockiert.

Prüfen Sie den Block ohne Kerzen. Wenn die Quelle während des Resets kein Ereignis bereitgestellt hat, ändert der Beginn eines neuen Tages den Zustand nicht. Wählen Sie den Intervall mit Eingabeereignissen aus und vergleichen Sie die Anzahl der Auslöser.

![Eigener Zweig zum Zurücksetzen des Flags nach Handelszeit](../../../../../../images/designer-session-flag.png)
