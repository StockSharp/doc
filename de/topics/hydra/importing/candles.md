# Kerzen

Um Kerzen zu importieren, wählen Sie im Hauptmenü der Anwendung den Eintrag **Importieren \=\> Kerzen**.

![Hydra Kerzen importieren](../../../images/hydra-import-candles.png)

## Kerzenimportprozess

1. **Importeinstellungen**.

   In der oberen Zeile des Panels werden der Datentyp, **Laufwerk** - der Speicher, in dem die Daten im Format [S#](../../api.md) gespeichert werden, das **Format** der Speicherung und die zu importierende **Datei** gewählt (sie kann mit der Schaltfläche **Durchsuchen...** ausgewählt werden). Darunter wird festgelegt, wie die Datei gelesen wird.

   **Allgemein**
   - **Datenverzeichnis** - der Ordner mit den Dateien, wenn nicht eine einzelne Datei, sondern alle passenden Dateien des Ordners importiert werden.
   - **Dateimaske** - Dateimaske, die beim Scannen des Verzeichnisses verwendet wird. Zum Beispiel Kerze \_\*.csv.
   - **Unterverzeichnisse** - Dateien auch in verschachtelten Ordnern suchen.
   - **Spaltentrennzeichen** - Spaltentrennzeichen. Tabulator wird als TAB bezeichnet.
   - **Zeile** - das Zeilenende in der Datei: CR LF, LF oder CR.
   - **Zeilen am Anfang überspringen** - Anzahl der Zeilen am Anfang der Datei, die übersprungen werden sollen (wenn sie Metainformationen enthalten).
   - **Intervall** - Häufigkeit der Datenaktualisierung.

   **Instrumente**
   - **Erweiterte Informationen** - Erweiterte importierte Felder im Speicher für erweiterte Informationen speichern
   - **Duplikate** - ob doppelte Instrumente aktualisiert werden, wenn sie bereits existieren.
   - **Instrumente ohne ID ignorieren** - Instrumente ohne Kennung überspringen.
2. Importparameter für [S#](../../api.md)-Felder konfigurieren.
   - **S#-Feld** - Wert des S#-Feldes (**Instrument**, **Handelsplatz** usw.).
   - **Zuordnungen** - Spaltenwert in der Datei dem StockSharp-Typ zuordnen (falls erforderlich).
   - **Format** - Datenformat. Wird typischerweise beim Import von Datums- und Zeitwerten verwendet (siehe [Trades](ticks.md)).
   - **Verwenden** - ob die Daten beim Import verwendet werden sollen.
   - **Feldreihenfolge** - Reihenfolge, in der die Eigenschaftsspalten des importierten Elements angeordnet sind.

     Wenn die importierte Datei zum Beispiel die folgende Vorlage hat:

     ```none
     {SecurityId.SecurityCode},{SecurityId.BoardCode},{OpenTime:yyyyMMdd},{OpenTime:default:HH:mm:ss},{OpenPrice},{HighPrice},{LowPrice},{ClosePrice},{TotalVolume}

     ```

     Dann entspricht die folgende Einstellung dieser Vorlage:![Hydra Import Kerzeneigenschaften](../../../images/hydra-import-prop-candles.png)

     Hier:

     Der Wert **Instrument** entspricht **{SecurityId.SecurityCode}** mit der fortlaufenden Nummer **0**.

     > [!TIP]
     > In der Programmierung ist die Ordnungsnummer des ersten Elements immer 0

     Der Wert **Handelsplatz** entspricht **{SecurityId.BoardCode}** mit der fortlaufenden Nummer **1**. Und so weiter.
   - **Standardmäßig** - Standardwert des Feldes. Er kann zum Beispiel für wiederholte Feldwerte verwendet werden (**Instrument** oder **Handelsplatz** beim Import von Trades, Orderbüchern usw., siehe [Trades](ticks.md)), wenn die entsprechende Information in der Datendatei fehlt.
   - **Null** - In einigen Fällen können beim Speichern von Daten einzelne Dateneigenschaften als "0" gespeichert werden, was ein Fehler ist. Beispielsweise kann der Preiswert aus verschiedenen Gründen 0 sein, was unzulässig ist und später zu einem fehlerhaften Lesen führt. Dies kann zu fehlerhafter Strategieausführung bei Strategien führen, die mit diesen Daten arbeiten, und folglich zu einem falschen Ergebnis. Durch Aktivieren des Kontrollkästchens gibt der Benutzer an, dass Daten in diesem Abschnitt, wenn sie 0 entsprechen, als leer geschrieben werden, also fehlen. Bei der weiteren Arbeit, zum Beispiel beim Testen, sieht der Benutzer einen Fehler wegen fehlender Daten, der auf einen fehlerhaften Datenimport hinweist. Tatsächlich ist dies ein Schutz des Benutzers vor "defekten" Daten für eine korrektere Arbeit.

   Der Benutzer kann eine große Anzahl von Eigenschaften für die heruntergeladenen Daten konfigurieren. Auf Basis der Vorlage der importierten Datei müssen Sie die Eigenschaft angeben und ihr die erforderliche Nummer in der Reihenfolge zuweisen.
3. Um eine Vorschau der Daten anzuzeigen, klicken Sie auf die Schaltfläche **Vorschau**.![Hydra Import Kerzenvorschau](../../../images/hydra-import-preview-candles.png)
4. Klicken Sie auf die Schaltfläche **Importieren**.

## Zwei Zeilen überprüfen

Klären Sie, zu welcher Zeit der Anbieter die Daten aufzeichnet. Dazu ist die Öffnungszeit erforderlich. Wenn die Datei die Schließzeit eines fünfminütigen Intervalls enthält, wird diese zunächst in die Startzeit des Intervalls umgerechnet. Die ursprüngliche Zeitzone wird festgelegt.

![Vorschau zweier Kerzenzeilen vor dem Import](../../../images/hydra-csv-bars-preview.png)

Nach der Importierung öffnen Sie das [Kerze aus der Festplatte](../working_with_data/view_and_export/candles.md) ohne Build aus einem anderen Datentyp. In der Tutorial-Datei beginnen die Zeilen um 12:00 und 12:05 UTC. Wenn sie in Moskauer Zeit angezeigt werden, erwarten Sie 15:00 und 15:05. Überprüfen Sie die Reihenfolge der maximalen und minimalen Werte sowie den Bruchteil des Volumens.
