# Portfoliooptimierung

Der [Designer](../../designer.md) kann eine Strategie gleichzeitig auf verschiedenen Instrumenten testen. Klicken Sie dazu auf die Schaltfläche [Optimierung](brute_force.md).

![Designer Portfoliotest](../../../images/designer-portfolio-testing.png)

Legen Sie in den Optimierungsparametern den Parameter **Handelsinstrument** fest und wählen Sie aus der Liste die Instrumente aus, für die Sie Tests durchführen möchten. Legen Sie im **Menüband** den Testzeitraum und den Marktdatenspeicher fest. Nach dem Klicken auf die Schaltfläche **Starten** beginnen die Tests gleichzeitig für alle Instrumente.

Halten Sie beim Anklicken der Zeilen im Auswahlfenster **Strg** gedrückt, um mehrere Instrumente auszuwählen.

## Eine Einstellung für zwei Instrumente

Wählen Sie beide Instrumente in der Liste aus, indem Sie **Ctrl** halten. Für einen schnellen gleitenden Durchschnitt stellen Sie beide Grenzen auf 15 ein. Für einen langsamen auf 30. Stellen Sie sicher, dass zwei Startvorgänge erwartet werden und beide die angegebenen Werte verwenden.

Für den 1. April 2025 wurden im Beispielhistorie Gewinne von 0,36 und eine Position von +1 für `SBER@MICEX` sowie Verluste von −0,31 mit einer Nullposition für `GAZP@TQBR` aufgezeichnet. Öffnen Sie getrennte Handelspositionen für Gazprom und überprüfen Sie zwei Verluste von 0,19 und 0,12. Einzelne Laufergebnisse simulieren nicht die Aufteilung eines einzelnen Kontobalances unter Instrumenten.

![Getrennte Ergebniszeilen für SBER und GAZP](../../../images/designer-multi-security.png)
