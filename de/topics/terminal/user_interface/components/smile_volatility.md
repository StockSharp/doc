# Smile-Volatilität

Die Komponente **Smile-Volatilität** ist eine grafische Darstellung des erwarteten Volatilitätsniveaus für Optionen mit demselben Basiswert und unterschiedlichen Strikes.

Die Optionen werden mit demselben Filter ausgewählt wie im [Optionsdesk](option_desk.md): Basiswert, Ablaufdatum, Strike-Bereich und die Optionen selbst.

Das Chart zeigt sieben Kurven: die implizite Volatilität der Calls und Puts zum besten Geldkurs, zum besten Briefkurs und zum Preis des letzten Trades sowie gestrichelt den **Durchschnitt** der Volatilität von Call und Put an jedem Strike. Unter dem Chart befindet sich eine Tabelle: **Strike**, die Volatilität von **Call** und **Put-Option** (zum Preis des letzten Trades oder, wenn es keine Trades gab, zum besten Geld- oder Briefkurs) und ihr **Durchschnitt**.

![Terminal Volatilitäts-Smile 00](../../../../images/terminal-smile-of-volatility-00.png)

## Vergleich zweier Linien

Öffnen Sie Optionskette und Volatilitätssmile nebeneinander. Wählen Sie denselben Basiswert, Verfall und Basispreisbereich. Lassen Sie in der Legende die zwei Volatilitätskurven desselben Optionstyps sichtbar, eine auf Basis des besten Geldkurses und eine auf Basis des besten Briefkurses. Vergleichen Sie für einen Basispreis die Werte zum selben Zeitpunkt mit der Optionskette.

![Implizite Volatilität der Geld- und Briefkurse von Calls für fünf Basispreise](../../../../images/terminal-volatility-bid-ask.png)

Nach dem Neustart prüfen Sie getrennt die wiederhergestellten Filter und die eingehenden neue Angebote. Die gespeicherten Skalengrenzen und markierten Linien beheben nicht die Optionssprache.

## Empfohlene Inhalte

[Optionsdesk](option_desk.md)

[Positionen (Optionen)](positions_options.md)
