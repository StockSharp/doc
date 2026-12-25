# Positionschart

![Designer Positionsgrafikoptionen 00](../../../../../../images/designer-graph-options-positions-00.png)

Der Würfel wird verwendet, um das **Diagramm der Optionspositionen** anzuzeigen.

Um das **Diagramm der Optionspositionen** anzuzeigen, müssen Sie die grafische Komponente **Diagramm der Optionspositionen** hinzufügen.

### Eingehende Anschlüsse

- **Modell** - das Berechnungsmodell (zum Beispiel Black-Scholes).
- **Preis des Basiswerts** - der Preis des Basiswerts.

![Designer Positionsgrafikoptionen 01](../../../../../../images/designer-graph-options-positions-01.png)

![Designer Positionsgrafikoptionen 02](../../../../../../images/designer-graph-options-positions-02.png)

## Aktuelle Bewertung und Zahlung zum Ablauf

Übergeben Sie den Optionskorb und den aktuellen Futureskurs an den Block **Positionen (Optionen)**. Fügen Sie vor dem Test die gleichnamige grafische Komponente hinzu. Das Beispiel verwendet einen Put mit Basispreis 105 000 und einen Call mit Basispreis 110 000.

Vergleichen Sie die Punkte unter dem ersten Strike, zwischen den Strikes und oberhalb des zweiten Strike. Am Verfallstag beträgt der inhärente Wert beider Optionen zwischen den Strikes null. Bei der Bewertung der Positionsergebnisse werden die bezahlten Premiums berücksichtigt. Für die aktuelle Bewertung wird die verbleibende Zeit berücksichtigt.

![Zwei Positionskurven für verschiedene Basiswertkurse](../../../../../../images/designer-option-profile.png)

## Empfohlene Inhalte

[Black-Scholes](black_scholes.md)
