# Griechen

![Griechen Bildschirmfoto](../../../../../../images/designer-greek-00.png)

Dieser Block wird verwendet, um die wichtigsten Optionsgriechen zum aktuellen Zeitpunkt zu berechnen: Delta, Gamma, Vega, Theta und Rho.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).
- **Preis des Basiswerts** - der Preis des Basiswerts.
- **Maximale Abweichung** bezeichnet die Volatilität als Dezimalzahl für die Berechnung der Prämie und der Optionskennzahlen.
- **Prämie** - der Optionspreis. Damit ermittelt der Block die implizite Volatilität, wenn **Wert** IV ist; für die übrigen Werte wird sie nicht benötigt.

### Ausgehende Anschlüsse

- **Ergebnis** — der ausgewählte Indikator, Premium oder implizierte Volatilität.

### Parameter

- **Wert** - kann den Typ eines Optionsgriechen annehmen: Delta, Gamma, Vega, Theta oder Rho, außerdem Prämie (der Optionspreis nach dem Modell) und IV (die implizite Volatilität in Prozent anhand des Eingangs **Prämie**). Bestimmt, welcher Wert vom Block ausgegeben wird.

## Wie Delta überprüft wird

Für die Berechnung der Prämie und der Optionskennzahlen geben Sie die Volatilität als Dezimalzahl ein, beispielsweise 0,28 für 28 %. Für die umgekehrte Berechnung wählen Sie die implizite Volatilität und übergeben den Optionspreis an den Eingang **Prämie**. Die Ausgabe erfolgt in Prozent.

Halten Sie den Zeitpunkt und alle übrigen Modellparameter konstant. Berechnen Sie für einen Ausgangskurs von 109 960 die Prämien bei 109 970 und 109 950. Teilen Sie die Differenz der Prämien durch 20 und vergleichen Sie den Näherungswert mit dem Delta beim Ausgangskurs. Für Vega und Rho wird hier eine Änderung um einen Prozentpunkt angesetzt, für Theta ein Tag.

![Optionskennzahl für eine Option auswählen](../../../../../../images/designer-option-greeks.png)

## Siehe auch

[Black-Scholes](black_scholes.md)
