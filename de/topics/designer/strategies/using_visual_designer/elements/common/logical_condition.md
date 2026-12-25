# Logische Bedingung

![Designer Logische Bedingung 00](../../../../../../images/designer-logical-condition-00.png)

Dieses Element wird verwendet, um eine logische Formel mit zwei Argumenten zu berechnen.

## Eingehende Anschlüsse

- **Markierung** – der Flag-Wert (kennzeichnet den Zustand und hat zwei Werte: gesetzt (true) und abgesenkt (false)).
- **Markierung** – der Flag-Wert (kennzeichnet den Zustand und hat zwei Werte: gesetzt (true) und abgesenkt (false)).

## Ausgehende Anschlüsse

- **Markierung** – der Flag-Wert (kennzeichnet den Zustand und hat zwei Werte: gesetzt (true) und abgesenkt (false)).

## Parameter

- **Operator** - ein vordefinierter Satz logischer Formeln: AND, OR, exklusives OR.

## Zwei Bedingungen überprüfen

Verbinden Sie ein Signal an einen Eingang und das Ergebnis der Prüfung der [aktuellen Position](../positions/current.md) an den anderen. **UND** erfordert, dass beide Werte wahr sind. Wenn ein Wert noch nicht eingetroffen ist, verwenden Sie den Debugger, um zu überprüfen, ob der zweite Eingang ein Ereignis erhalten hat. Ein nicht genutzter zusätzlicher Anschluss stellt keine zusätzliche Bedingung dar.

## Siehe auch

[Formel](formula.md)
