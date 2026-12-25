# Erster Start

Beim ersten Start bietet Hydra an, Datenquellen auszuwählen. Später wird dasselbe Fenster mit der Schaltfläche **Quellen** in der Symbolleiste oder über das Menü **Datei** geöffnet.

![Hydra Quelle hinzufügen](../../images/hydra-source-add.png)

Markieren Sie die erforderlichen Quellen — Sie können sowohl auf das Kontrollkästchen als auch auf den Namen klicken. Die Filter links grenzen die Liste ein: Börsenplatz, Datentyp, Kosten; das Feld **Suchen** sucht nach dem Namen. Als Beispiel markieren wir **ByBit** und klicken auf **Ausgewählte hinzufügen**.

Danach öffnet sich ein gleichartiges Fenster mit den Hilfsprogrammen — Aufgaben, die keine Daten herunterladen, sondern mit bereits heruntergeladenen Daten arbeiten: Import und Export nach Zeitplan, Konvertierung, Sicherung in die Cloud. Weitere Details dazu finden Sie im Abschnitt [Aufgaben](tasks.md). Wenn Sie vorerst keine Hilfsprogramme benötigen, klicken Sie auf **Abbrechen**.

![Fenster mit den Hilfsprogrammen von Hydra](../../images/hydra-tasks.png)

Für jede hinzugefügte Quelle fragt Hydra, ob sie jetzt aktiviert werden soll. Eine aktivierte Quelle lädt Daten herunter, wenn die Schaltfläche **Start** gedrückt wird; eine deaktivierte wird übersprungen. Antworten Sie mit **Ja**.

Die Quelle erscheint im Panel **Aufgaben** links, und in der Mitte öffnet sich ihr Panel: die Instrumententabelle, darunter die Einstellungen der empfangenen Daten, rechts die Verbindungseinstellungen.

![Hydra Schnellstart 01](../../images/hydra-quick-start-01.png)

## Instrumente

> [!TIP]
> Daten werden nur für die Instrumente heruntergeladen, die der Quelle hinzugefügt wurden.

Direkt nach dem Hinzufügen hat die Quelle nur das Hilfsinstrument **ALL@ALL** — „alle Instrumente der Quelle“. Darüber werden die Daten heruntergeladen, die die Quelle für alle ihre Instrumente auf einmal liefern kann. Als Beispiel fügen wir das Spot-Paar BTCUSDT hinzu.

1. Klicken Sie auf die Schaltfläche **Instrumente hinzufügen** ![Hydra Schaltfläche Hinzufügen](../../images/hydra-add.png) über der Instrumententabelle. Es öffnet sich ein Auswahlfenster: links die Instrumente, die Hydra kennt, rechts die für die Quelle ausgewählten.

   ![Erster Start Bildschirmfoto 2](../../images/hydra-securities.png)

2. Beim ersten Mal ist die Liste links leer: Hydra kennt noch kein einziges Instrument. Klicken Sie auf **Instrumente herunterladen**. Im geöffneten Fenster werden die Suchbedingungen festgelegt; das Kontrollkästchen **Alle** fordert von der Quelle die gesamte Liste an.

   ![Hydra alle Instrumente auswählen](../../images/hydra-securities-choose-all.png)

   Bei einer Reihe von Quellen können Sie statt der gesamten Liste die benötigten Instrumente [angeben](prepare_for_download/instruments_list.md).

3. Klicken Sie auf **OK**. Wenn die Quelle antwortet, meldet Hydra, wie viele neue Instrumente hinzugefügt wurden, und sie erscheinen in der Liste links. Der Zähler über der Liste zeigt, wie viele Instrumente sichtbar und wie viele insgesamt bekannt sind; das Kontrollkästchen **Nur ByBit** blendet die Instrumente aus, die bereits andere Quellen herunterladen.

   ![Hydra vollständige Instrumentenliste](../../images/hydra-security-full-list.png)

4. Beginnen Sie, den Code des Instruments in das Feld **Suche** über der Liste einzugeben.

   ![Hydra vollständige Instrumentenliste 00](../../images/hydra-security-full-list-00.png)

5. Verschieben Sie das Instrument per Doppelklick oder mit der Pfeilschaltfläche nach rechts und klicken Sie auf **OK**.

   ![Hydra vollständige Instrumentenliste 01](../../images/hydra-security-full-list-01.png)

## Datentypen und Zeitraum

Nach der Auswahl der Instrumente fragt Hydra, welche Daten für sie heruntergeladen werden sollen. Wir markieren **Ticks** und Fünf-Minuten-Kerzen **TF: 00:05:00** — jeder Klick fügt der Auswahl einen weiteren Typ hinzu.

![Hydra Marktdatentyp auswählen](../../images/hydra-type-market-data-choose.png)

Das Datum **Von** ist der Beginn der Historie. Das Kontrollkästchen **In Echtzeit fortsetzen** lässt die Quelle auch dann weiter Daten empfangen, wenn die Historie heruntergeladen ist; das Datum **Bis** wird dabei nicht benötigt. Wie viel Historie die Quelle liefert, hängt von ihr selbst ab.

Nach **OK** erscheint das Instrument in der Tabelle der Quelle. Die Tabelle ist baumartig: In der Zeile des Instruments steht sein Code, darunter die ausgewählten Datentypen mit Anfangs- und Enddatum.

![Hydra Marktdaten auswählen](../../images/hydra-choose-market-data.png)

Wenn für ein Instrument kein einziger Datentyp ausgewählt ist oder Preisschritt, Volumenschritt oder Anzahl der Nachkommastellen nicht festgelegt sind, erscheint links in seiner Zeile das Symbol ⚠. Der Tooltip des Symbols erklärt, was fehlt.

Unter der Tabelle befinden sich die Einstellungen der darin markierten Zeilen. Markieren Sie eine oder mehrere Zeilen, und die Einstellungen werden auf alle gleichzeitig angewendet:

- **Datentypen** — welche Daten empfangen werden. Die Auswahl hängt von der Quelle ab.

  ![Hydra Schnellstart 02 00](../../images/hydra-quick-start-02-00.png)

- **Kerzen-Zeitrahmen** — welche Kerzen heruntergeladen werden. Die Liste der Zeitrahmen hängt ebenfalls von der Quelle ab; **Benutzerdefiniert** öffnet ein Fenster, in dem ein [eigener Kerzentyp](prepare_for_download/custom_candles.md) festgelegt wird.

  ![Hydra Schnellstart 02](../../images/hydra-quick-start-02.png)

- **Von** und **Bis** — der Zeitraum des Herunterladens. Ohne Enddatum lädt die Quelle alles herunter, was bis heute verfügbar ist, und wenn sie in Echtzeit arbeiten kann und das Kontrollkästchen **Echtzeit** gesetzt ist, empfängt sie auch danach weiter Daten.

  **Kerzenaufbau** — woher die Kerzen genommen werden: **Laden** — fertig von der Quelle, **Aufbau** — von Hydra selbst aufbauen, **Laden und aufbauen** — laden und fehlende aufbauen. **Aufbaufeld** — woraus aufgebaut wird: aus dem Preis des letzten Trades, der Mitte des Spreads, dem besten Preis usw. Kerzen aufzubauen ist praktisch, wenn die Quelle sie nicht im benötigten Zeitrahmen liefert.

  ![Hydra Schnellstart 02 01](../../images/hydra-quick-start-02-01.png)

## Herunterladen

Klicken Sie in der Symbolleiste auf **Start**. Die Quelle verbindet sich und beginnt mit dem Herunterladen. Der Fortschritt ist im Panel **Protokolle** unten im Fenster zu sehen, und die Statusleiste zählt die empfangenen Daten: **C** — Kerzen, **T** — Ticks usw. Die Protokolle werden außerdem in Dateien im Ordner von Hydra gespeichert.

![Hydra Hauptansicht nach dem Start](../../images/hydra-main-start.png)

Sie können auch [weitere Quellen](data_sources/select_source.md) hinzufügen.

Die heruntergeladenen Daten können [angezeigt](working_with_data/view_and_export.md) werden, aus ihnen können [Kerzen aufgebaut](working_with_data/candles_generation.md) werden, und sie können in verschiedene Formate [exportiert](working_with_data/export_data.md) werden.

## Warum ist der Zähler größer als die Anzahl der Kerzen?

Zunächst prüfen Sie, welche Aufgaben auf der linken Seite aufgelistet sind. Der Schalter am Quellpunkt ermöglicht das Starten. Der Loadprozess beginnt durch Klicken der **Start**-Schaltfläche. Im Toolbar überprüfen Sie das Zeitintervall, beide Datumsangaben und die **Aus**-Kontrollkästchen. Um die Echtzeitdaten für einen geschlossenen Tag zu deaktivieren, deaktivieren Sie die Empfangsweise von Echtzeitdaten.

![Zwei Spot-Paare mit Fünfminutenkerzen in der Quellaufgabe](../../images/hydra-source-two-pairs.png)

In einem Instrument über einen Tag ohne Lücken gibt es 288 fünfminütige Kerzen. Im Beispiel für zwei Pärige war bereits ein Tag von BTCUSDT auf der Festplatte vorhanden. Bei der ersten Startphase kamen 288 ETHUSDT-Kerzen an, gefolgt von der letzten BTCUSDT-Kerze. Der Zähler zeigte 289 Nachrichten an. Bei einem anschließenden Neustart kamen nur die beiden neuesten Kerzen an. Der Inhalt beider Dateien blieb unverändert.

Um die Ergebnisse zu überprüfen, beenden Sie die Quelle und öffnen [gespeicherte Kerzen](working_with_data/view_and_export/candles.md). Vergleichen Sie die Anzahl der einzigartigen Offenzeiten jeweils für jedes Instrument.

**Sehen Sie sich das [Video-Tutorial](videos/first_start.md) an**.
