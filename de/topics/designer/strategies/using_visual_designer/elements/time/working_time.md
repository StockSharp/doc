# Arbeitszeit

![Designer Arbeitszeit 00](../../../../../../images/designer-working-time-00.png)

Dieser Block wird verwendet, um die Arbeitszeit für die Strategie zu bestimmen. Zum Beispiel lässt sich damit festlegen, wann für ein bestimmtes Instrument gehandelt wird oder wann die Strategie handeln darf.
#### Eingehende Anschlüsse

- **Beliebige Daten** - der Block akzeptiert jeden Wert, entnimmt ihm aber den Zeitstempel, der anschließend mit den Parametern des Blocks verglichen wird.
#### Ausgehende Anschlüsse

- **Markierung** - ein Flag, das bestimmt, ob der Zeitstempel den Parametern des Blocks entspricht (true) oder nicht (false).
#### Parameter

- **Zeit von** - die Startzeit der Arbeitszeit.
- **Zeit bis** - die Endzeit der Arbeitszeit.

Der Block kann verwendet werden, um zu bestimmen, wann der Handel für mehrere Instrumente von verschiedenen Handelsplattformen durchgeführt wird.

![Designer Arbeitszeit 01](../../../../../../images/designer-working-time-01.png)

## Zeitgrenzen der Planung

Um zu überprüfen, stellen Sie **Von** auf 07:05 und **Bis** auf 07:10 UTC. Vergleichen Sie die Ereignisse am Anfang, am Ende und nach dem Zeitraum. Beide Grenzen sind inklusiv. Während der Pause, wenn keine Eingabe eintritt, tritt auch keine neue logische Reaktion auf. Dies können Sie über einen Breakpoint im Quellcode [Zeit](current_time.md) überprüfen.

## Siehe auch

[Handel erlaubt](trade_allow.md)
