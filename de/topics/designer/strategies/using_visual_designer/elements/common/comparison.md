# Vergleich

![Vergleich Bildschirmfoto](../../../../../../images/designer-comparison-00.png)

Ein Element wird verwendet, um zwei Eingabeobjekte zu vergleichen.

## Eingehende Anschlüsse

- **Wert 1** – Werte, die verglichen werden können (zum Beispiel ein numerischer Wert, eine Zeichenfolge, ein Indikatorwert usw.).
- **Wert 2** – Werte, die verglichen werden können (zum Beispiel ein numerischer Wert, eine Zeichenfolge, ein Indikatorwert usw.).

## Ausgehende Anschlüsse

- **Markierung** – der Flag-Wert (zeigt den Zustand an und hat zwei Werte: oben (true) und unten (false)).

## Parameter

- **Links** – der Parameter, dessen Wert auf der linken Seite des Vergleichs verwendet wird.
- **Operator** – die Bedingung, nach der die übergebenen Werte verglichen werden müssen.
- **Rechts** – der Parameter, dessen Wert auf der rechten Seite des Vergleichs verwendet wird.

Wenn Sie den Operator ändern, ändert sich der Würfelname automatisch in den Namen des Operators.

## Status und Übergang

Um zu überprüfen, ob die erste Moving Average oberhalb der zweiten liegt, wählen Sie `>`. Das Ergebnis kann mehrere Kerzen lang wahr bleiben. [Kreuzung](crossing.md) erkennt einen Wechsel in ihrer relativen Reihenfolge. Legen Sie Breakpoints auf beide Ausgaben und vergleichen Sie, wie oft jede ausgelöst wird. Ein fehlender Ereignis und ein falscher Wert haben unterschiedliche Bedeutungen.

## Empfohlene Inhalte

[Indikator](indicator.md)
