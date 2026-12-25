# Ausübungspreise

![Ausübungspreise Bildschirmfoto](../../../../../../images/designer-derivatives-00.png)

Der Würfel wird verwendet, um eine Liste von Optionen anhand eines angegebenen Filters zu erhalten.

### Eingehende Anschlüsse

- **Handelsinstrument** - das Instrument, also der Basiswert.

### Ausgehende Anschlüsse

- **Optionen** - die Liste der Optionen auf den Basiswert.

### Parameter

- **Optionstyp** - der Optionstyp kann Call-Option oder Put-Option sein.
- **Verfallsdatum** - das Verfallsdatum der Option.
- **Strike (←)** — Anzahl der Schritte unter dem zentralen Strike. Ein leeres Feld lässt diese Seite unbeschränkt.
- **Strike (→)** — Anzahl der Schritte über dem zentralen Strike. Bei einem Schritt von 500 entspricht ein Verschiebung um drei Schritte 1 500 Punkten.

## Zwei Optionen mit dem gleichen Strike auswählen

Geben Sie das zugrundeliegende Asset, den Verfallstermin und den Typ **Call** oder **Put-Option** an. Die Verschiebungen links und rechts werden durch die Anzahl der Schritte entlang der verfügbaren Ausübungspreise definiert. Um die Korrektheit zu überprüfen, stellen Sie zunächst beide Grenzen auf null ein, und vergleichen Sie dies mit dem Bereich, der einen Schritt nach links und zwei Schritte nach rechts umfasst.

Auf der Beispielsammlung `RIM5@FORTS` mit Ablaufdatum 19. Juni 2025 und ohne Auswahl nach Typ ergeben sich für den zentralen Strike 110 000 zwei Verträge. Falls nur ein Vertrag eintrifft, prüfen Sie den Typ sowie die Gegenwart beider Einträge in der Referenzliste.

![Optionstyp, Verfall und Basispreisbereich](../../../../../../images/designer-strike-filter.png)

## Empfohlene Inhalte

[Kreuzung](../common/crossing.md)
