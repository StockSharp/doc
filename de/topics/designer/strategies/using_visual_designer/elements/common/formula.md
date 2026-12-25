# Formel

![Formel Bildschirmfoto](../../../../../../images/designer-universal-formula-00.png)

Ein Würfel wird verwendet, um eine mathematische Formel mit einer beliebigen Anzahl von Argumenten zu berechnen. Sie können eine Formel aus der verfügbaren Liste auswählen oder eine eigene schreiben. Beim Schreiben einer eigenen Formel wird die Anzahl der eingehenden Anschlüssen automatisch bestimmt.

## Eingehende Anschlüsse

- **Wert** – der Wert, mit dem mathematische Operationen durchgeführt werden können (zum Beispiel eine Zahl oder ein Indikator). Die Anzahl der Eingangswerte hängt von der Formel ab.

## Ausgehende Anschlüsse

- **Ergebnis** – berechneter Wert der mathematischen Formel.

## Parameter

- **Formel** – vordefinierter Satz mathematischer Formeln.

Zusammen mit den standardmäßigen mathematischen Operatoren können Sie die folgenden Funktionen verwenden:

- **abs(a)** - gibt den absoluten Wert einer Zahl zurück.
- **acos(a)** - gibt den Winkel zurück, dessen Kosinus der angegebenen Zahl entspricht.
- **asin(a)** - gibt den Winkel zurück, dessen Sinus der angegebenen Zahl entspricht.
- **atan(a)** - gibt den Winkel zurück, dessen Tangens der angegebenen Zahl entspricht.
- **ceiling(a)** - gibt die kleinste ganze Zahl zurück, die größer oder gleich einer angegebenen Zahl ist.
- **cos(a)** - gibt den Kosinus des angegebenen Winkels zurück.
- **exp(a)** - gibt den Wert von **e** potenziert mit der angegebenen Potenz zurück.
- **floor(a)** - gibt die größte ganze Zahl zurück, die kleiner oder gleich der angegebenen Zahl ist.
- **log(a)** - gibt den natürlichen Logarithmus (zur Basis **e**) der angegebenen Zahl zurück.
- **log10(a)** - gibt den Logarithmus zur Basis 10 der angegebenen Zahl zurück.
- **max(a, b)** - gibt die größere von zwei Dezimalzahlen zurück.
- **min(a, b)** - gibt die kleinere von zwei Dezimalzahlen zurück.
- **pow(a, b)** - gibt die angegebene Zahl potenziert mit der angegebenen Potenz zurück.
- **sign(a)** - gibt eine ganze Zahl zurück, die das Vorzeichen der angegebenen Zahl angibt.
- **sin(a)** - gibt den Sinus des angegebenen Winkels zurück.
- **sqrt(a)** - gibt die Quadratwurzel der angegebenen Zahl zurück.
- **tan(a)** - gibt den Tangens des angegebenen Winkels zurück.
- **truncate(a)** - berechnet den ganzzahligen Teil der angegebenen Zahl.

## Kerzenbereich und Schwellenwertüberschreitung

Lesen Sie `HighPrice` und `LowPrice` aus der gleichen Kerze. Verbinden Sie das Hoch mit dem Eingang `a` und das Niedrigste mit `b`. Prüfen Sie drei verschiedene Ergebnisse.

| Was zu lernen | Ausdruck |
|---|---|
| Bereichgröße | `a - b` |
| Ist der Schwellenwert überschritten? | `a - b > 2` |
| Überschussmenge unter derselben Auswahl | `a - b - 2` |

Wenn Sie den Schwellenwert auf 1,50 ändern, schreiben Sie in den Ausdrücken `1.5`. Passen Sie sowohl die Bedingung als auch die Berechnung der Überschreitung an. Bei einer Kerze genau am Schwellenwert ergibt der strikte Vergleich „falsch“.

![Hoch und Tief derselben Kerze als Formeleingaben](../../../../../../images/designer-range-formula.png)

## Empfohlene Inhalte

[Indikator](indicator.md)
