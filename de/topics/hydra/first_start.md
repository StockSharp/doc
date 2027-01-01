# Erster Start

Beim ersten Start bietet Hydra an, Datenquellen auszuwählen. Später wird dasselbe Fenster mit der Schaltfläche **Quellen** in der Symbolleiste oder über das Menü **Datei** geöffnet.

![Quellen • ByBit](../../images/hydra-source-add.png)

Markieren Sie die erforderlichen Quellen — Sie können sowohl auf das Kontrollkästchen als auch auf den Namen klicken. Die Filter links grenzen die Liste ein: Börsenplatz, Datentyp, Kosten; das Feld **Suchen** sucht nach dem Namen. Als Beispiel markieren wir **ByBit** und klicken auf **Ausgewählte hinzufügen**.

Danach öffnet sich ein gleichartiges Fenster mit den Hilfsprogrammen — Aufgaben, die keine Daten herunterladen, sondern mit bereits heruntergeladenen Daten arbeiten: Import und Export nach Zeitplan, Konvertierung, Sicherung in die Cloud. Weitere Details dazu finden Sie im Abschnitt [Aufgaben](tasks.md). Wenn Sie vorerst keine Hilfsprogramme benötigen, klicken Sie auf **Abbrechen**.

![Fenster mit den Hilfsprogrammen von Hydra](../../images/hydra-tasks.png)

Für jede hinzugefügte Quelle fragt Hydra, ob sie jetzt aktiviert werden soll. Eine aktivierte Quelle lädt Daten herunter, wenn die Schaltfläche **Start** gedrückt wird; eine deaktivierte wird übersprungen. Antworten Sie mit **Ja**.

Die Quelle erscheint im Panel **Aufgaben** links, und in der Mitte öffnet sich ihr Panel: die Instrumententabelle, darunter die Einstellungen der empfangenen Daten, rechts die Verbindungseinstellungen.

![ByBit • Instrumente, Verbindung](../../images/hydra-quick-start-01.png)

## Instrumente

> [!TIP]
> Daten werden nur für die Instrumente heruntergeladen, die der Quelle hinzugefügt wurden.

Direkt nach dem Hinzufügen hat die Quelle nur das Hilfsinstrument **ALL@ALL** — „alle Instrumente der Quelle“. Darüber werden die Daten heruntergeladen, die die Quelle für alle ihre Instrumente auf einmal liefern kann. Als Beispiel fügen wir das Spot-Paar BTCUSDT hinzu.

1. Klicken Sie auf die Schaltfläche **Instrumente hinzufügen** ![Hydra Schaltfläche Hinzufügen](../../images/hydra-add.png) über der Instrumententabelle. Es öffnet sich ein Auswahlfenster: links die Instrumente, die Hydra kennt, rechts die für die Quelle ausgewählten.

   ![Instrumente auswählen](../../images/hydra-securities.png)

2. Fehlt das Instrument in der linken Liste, klicken Sie auf **Herunterladen**. Deaktivieren Sie **Alle** und geben Sie unter **Code** den Wert **BTCUSDT** ein, um nur passende Instrumente abzufragen.

   ![Instrumente herunterladen • Code BTCUSDT](../../images/hydra-securities-choose-all.png)

   Bei einer Reihe von Quellen können Sie statt der gesamten Liste die benötigten Instrumente [angeben](prepare_for_download/instruments_list.md).

3. Klicken Sie auf **OK**. Nach der Suche meldet Hydra, wie viele Instrumente hinzugefügt wurden. Der Zähler zeigt die Anzahl der sichtbaren Instrumente und die Gesamtzahl an. Mit dem ByBit-Filter sehen Sie nur die von dieser Aufgabe ermittelten Instrumente.

   ![ByBit • Instrumente](../../images/hydra-security-full-list.png)

4. Geben Sie unter **Suche** den Wert **BTCUSDT** ein. Das Spot-Paar und ein Futures-Kontrakt können denselben Code haben. Wählen Sie für dieses Beispiel **BTCUSDT** am Handelsplatz **BBIT** mit dem Typ Kryptowährung.

   ![Suche • BTCUSDT / BBIT](../../images/hydra-security-full-list-00.png)

5. Verschieben Sie das Instrument per Doppelklick oder mit der Pfeilschaltfläche nach rechts und klicken Sie auf **OK**.

   ![Ausgewählt • BTCUSDT / BBIT](../../images/hydra-security-full-list-01.png)

## Datentypen und Zeitraum

Klicken Sie in der Liste der Datentypen auf **Ticks** und **m5**. Damit erhalten Sie für das Paar sowohl einzelne Abschlüsse als auch Fünf-Minuten-Kerzen.

![Datentypen auswählen • Ticks, m5](../../images/hydra-type-market-data-choose.png)

Für einen festen Zeitraum füllen Sie **Von** und **Bis** aus. Leeren Sie **Bis**, um nach dem Laden der Historie weiter Daten zu empfangen. Quelle und Lizenz müssen Echtzeitdaten unterstützen. Schlägt die Lizenzprüfung fehl, stellt Hydra das Enddatum wieder her.

Nach **OK** erscheint das Instrument in der Tabelle der Quelle. Die Tabelle ist baumartig: In der Zeile des Instruments steht sein Code, darunter die ausgewählten Datentypen mit Anfangs- und Enddatum.

![BTCUSDT@BBIT • Ticks, m5](../../images/hydra-choose-market-data.png)

Wenn für ein Instrument kein einziger Datentyp ausgewählt ist oder Preisschritt, Volumenschritt oder Anzahl der Nachkommastellen nicht festgelegt sind, erscheint links in seiner Zeile das Symbol ⚠. Der Tooltip des Symbols erklärt, was fehlt.

Wählen Sie die Zeile eines Datentyps aus, um die Einstellungen unter der Tabelle zu bearbeiten. Sie können auch mehrere Zeilen gleichzeitig ändern.

- **Datentypen** — welche Daten empfangen werden. Die Auswahl hängt von der Quelle ab.

  ![Datentypen • Kerzen m5](../../images/hydra-quick-start-02-00.png)

- Öffnen Sie die Kerzenliste neben den Schaltflächen für die Datentypen. Wählen Sie einen oder mehrere Zeitrahmen. Über **Benutzerdefiniert** können Sie [eigene Kerzen definieren](prepare_for_download/custom_candles.md).

  ![Kerzen-Zeitrahmen • m5](../../images/hydra-quick-start-02.png)

- Ändern Sie **Von** und **Bis**. Wenn Sie nur **m5** auswählen, bleiben die Datumsangaben für Ticks unverändert.

  Klicken Sie unter der Tabelle auf **Einstellungen**. Sie können fertige Kerzen laden, Kerzen aus anderen Daten bilden oder nur fehlende Kerzen ergänzen. Zum Bilden von Kerzen wählen Sie die Eingangsdaten und das Preisfeld.

  ![Kerzen • Von, Bis, Einstellungen](../../images/hydra-quick-start-02-01.png)

## Herunterladen

Wählen Sie zum Prüfen einen vollständigen Tag. Im Beispiel ist für **m5** als Anfangs- und Enddatum der 18. Dezember 2026 eingestellt. Ticks sind deaktiviert. Klicken Sie auf **Start** und verfolgen Sie den Fortschritt in der Zeile **m5**. Für diesen Tag erhielt Hydra von ByBit 288 Fünf-Minuten-Kerzen für BTCUSDT. In der Statusleiste zählt **C** die empfangenen Kerzen und **T** die Ticks.

![ByBit • BTCUSDT, m5 • 288 / 288](../../images/hydra-main-start.png)

Sie können auch [weitere Quellen](data_sources/select_source.md) hinzufügen.

Die heruntergeladenen Daten können [angezeigt](working_with_data/view_and_export.md) werden, aus ihnen können [Kerzen aufgebaut](working_with_data/candles_generation.md) werden, und sie können in verschiedene Formate [exportiert](working_with_data/export_data.md) werden.

## Warum ist der Zähler größer als die Anzahl der Kerzen?

Der Schalter links aktiviert die Aufgabe. Mit **Start** starten Sie die Datenübertragung. Bleiben die Daten aus, prüfen Sie den Zeitraum und stellen Sie sicher, dass der benötigte Datentyp aktiviert ist. Im Protokoll unten im Fenster sehen Sie Einzelheiten zur Verbindung.

![Zwei Spot-Paare mit Fünfminutenkerzen in der Quellaufgabe](../../images/hydra-source-two-pairs.png)

In einem Instrument über einen Tag ohne Lücken gibt es 288 fünfminütige Kerzen. Im Beispiel für zwei Pärige war bereits ein Tag von BTCUSDT auf der Festplatte vorhanden. Bei der ersten Startphase kamen 288 ETHUSDT-Kerzen an, gefolgt von der letzten BTCUSDT-Kerze. Der Zähler zeigte 289 Nachrichten an. Bei einem anschließenden Neustart kamen nur die beiden neuesten Kerzen an. Der Inhalt beider Dateien blieb unverändert.

Um die Ergebnisse zu überprüfen, beenden Sie die Quelle und öffnen [gespeicherte Kerzen](working_with_data/view_and_export/candles.md). Vergleichen Sie die Anzahl der einzigartigen Offenzeiten jeweils für jedes Instrument.

**Sehen Sie sich das [Video-Tutorial](videos/first_start.md) an**.
