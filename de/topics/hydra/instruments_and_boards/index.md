# Index

Mit [Hydra](../../hydra.md) können Sie einen eigenen Index erstellen.

Wählen Sie im Menü **Marktdaten** den Eintrag **Instrumente**, sodass das Panel **Instrumente** angezeigt wird.

Prüfen Sie vor dem Erstellen des **Index**, welche Marktdaten verfügbar sind. Wählen Sie den Pfad aus, in dem die Daten gespeichert sind, und betrachten Sie nacheinander die Instrumente, die in die Berechnung des Index eingehen sollen. Wenn Lücken vorhanden sind, laden Sie die erforderlichen Marktdaten aus einer unterstützten Datenquelle herunter.

![Hydra Prüfung der Continuous-Futures-Daten](../../../images/hydra-continuous-futures-check-data.png)

Als Beispiel betrachten wir den Instrumentenverhältnis-Index AAPL@NYSE\/GOOG@NYSE.

1. Der erste Schritt besteht darin, den **Index** zu erstellen. Klicken Sie im Panel **Instrumente** auf die Schaltfläche **Neuer Index** ![Hydra Wertpapierindex 00](../../../images/hydra-index-sec-00.png).
2. Das folgende Fenster erscheint: ![Hydra Wertpapierindex](../../../images/hydra-index-sec.png)
3. Um das **Index**-Instrument zu erstellen, geben Sie einen Namen an und fügen die mathematische Formel für eine Kombination mehrerer Instrumente hinzu. Neben den Standardoperatoren der Mathematik können Sie die folgenden Funktionen verwenden:
   - **abs(a)** - Gibt den Absolutwert einer Zahl zurück.
   - **acos(a)** - Gibt den Winkel zurück, dessen Kosinus der angegebenen Zahl entspricht.
   - **asin(a)** - Gibt den Winkel zurück, dessen Sinus der angegebenen Zahl entspricht.
   - **atan(a)** - Gibt den Winkel zurück, dessen Tangens der angegebenen Zahl entspricht.
   - **ceiling(a)** - Gibt die kleinste ganze Zahl zurück, die größer oder gleich der angegebenen Zahl ist.
   - **cos(a)** - Gibt den Kosinus des angegebenen Winkels zurück.
   - **exp(a)** - Gibt den Wert von **e** potenziert mit dem angegebenen Exponenten zurück.
   - **floor(a)** - Gibt die größte ganze Zahl zurück, die kleiner oder gleich der angegebenen Zahl ist.
   - **log(a)** - Gibt den natürlichen Logarithmus (Basis **e**) der angegebenen Zahl zurück.
   - **log10(a)** - Gibt den Logarithmus zur Basis 10 der angegebenen Zahl zurück.
   - **max (a, b)** - Gibt die größere von zwei Dezimalzahlen zurück.
   - **min(a, b)** - Gibt die kleinere von zwei Dezimalzahlen zurück.
   - **pow(a, b)** - Gibt die angegebene Zahl potenziert mit dem angegebenen Exponenten zurück.
   - **sign(a)** - Gibt eine ganze Zahl zurück, die das Vorzeichen der angegebenen Zahl angibt.
   - **sin(a)** - Gibt den Sinus des angegebenen Winkels zurück.
   - **sqrt (a)** - Gibt die Quadratwurzel der angegebenen Zahl zurück.
   - **tan(a)** - Gibt den Tangens des angegebenen Winkels zurück.
   - **truncate(a)** - Berechnet den ganzzahligen Anteil der angegebenen Zahl.
4. Geben Sie die mathematische Operation ein, mit der der Index berechnet werden soll. ![Hydra Wertpapierindex 01](../../../images/hydra-index-sec-01.png)
5. Wählen Sie danach im Menü **Marktdaten** den Eintrag [Kerzen](../working_with_data/view_and_export/candles.md), wählen Sie das erstellte **Index**-Instrument und den Datenzeitraum aus, setzen Sie im Feld **Erstellen aus:** den Wert **Zusammengesetztes Element** und klicken Sie dann auf ![Hydra Suchschaltfläche](../../../images/hydra-find.png). ![Hydra Kerzenindex](../../../images/hydra-index-candle.png)

Die erzeugten Daten können in die Formate Excel, XML oder TXT exportiert werden. Der Export erfolgt über die Dropdown-Liste.

![Hydra Datenexport](../../../images/hydra-export.png)

## Prüfen Sie die Formel für eine einzelne Kerze

Um eine Beziehung zwischen zwei Spot-Preisen zu erstellen, geben Sie `BTCUSDT@BNB / ETHUSDT@BNB` ein. Nach dem Divisionszeichen beginnen Sie mit dem Eingeben des zweiten Codes und wählen den erforderlichen Handelsplatz aus den Vorschlägen. Klicken Sie auf **Überprüfen**. Im Falle eines Fehlers überprüfen Sie zunächst, ob beide Einträge in der Referenzliste vorhanden sind.

![Geprüfte Indexformel mit zwei Instrumenten](../../../images/hydra-ratio-index.png)

Öffnen Sie beide Serien mit dem gleichen Intervall und Zeitzone. Alle Zeilen anhand der Öffnungszeit ausrichten. Teilen Sie den Schlusspreis von BTCUSDT durch den Schlusspreis von ETHUSDT für das gleiche Intervall. Wenn ein Kerzenfehler vorliegt, können benachbarte Zeilen in der Reihenfolge zu unterschiedlichen Zeiten gehören.
