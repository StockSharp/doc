# Level 1

![Designer Ebene 1 00](../../../../../../images/designer-level-1-00.png)

Dieser Block wird verwendet, um **Level1**-Daten für ein Instrument zu empfangen.

### Eingehende Anschlüsse

- **Handelsinstrument** – das Instrument, für das **Level1**-Daten empfangen werden müssen.

### Ausgehende Anschlüsse

- **Änderung** – **Level1**-Werte des verfolgten Parameters.

### Parameter

- **Wert** – der **Level1**-Parameter, der verfolgt werden muss.
- **Bei Signal abonnieren** – Daten erst nach Eintreffen eines Auslösers abonnieren.

## Zwei Seiten des Angebots

Wählen Sie den besten Kauf- und Verkaufspreis aus zwei Quellen für ein Instrument. Übergeben Sie die Updates an [Synchronisierung](../common/sync.md). Berechnen Sie den Spread zwischen Verkaufs- und Kaufpreis nur nach Erhalt der Paarung. Vor dem ersten Kauf ist ein Verkaufspreis noch nicht vorhanden, sodass der Spread nicht definiert ist.

![Geld- und Briefkurs vor Berechnung der Spanne prüfen](../../../../../../images/designer-level-one-spread.png)

## Siehe auch

[Ticks](ticks.md)
