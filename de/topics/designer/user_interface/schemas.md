# Diagramm Panel

Auf der **Allgemein**-Registerkarte klicken Sie auf **Schemas**. Wählen Sie den Ordner aus und klicken Sie dann zweimal auf den Namen der Strategie oder des Elements. Der Editor öffnet sich in der Mitte. Wenn mehrere Beispiele denselben Namen haben, vergleichen Sie ihre Symbole und Beschreibungen. Zum Beispiel weist das **Sma**-Schema ein Symbol mit verbundenen Blöcken auf.

![Vollständige Strategiebeschreibung in einer Zeile](../../../images/designer-single-line-description.png)

## Suchen und Beschreibung

Klicken Sie im Baum und drücken Sie **Ctrl+F**. Die Suche berücksichtigt den Namen, die Beschreibung, die Identifikation und die Art. Drücken Sie **Esc**, um die Suchleiste zu schließen und den gesamten Baum anzuzeigen.

Die Spalte **Beschreibung** wird an den Inhalt angepasst. Langtext bleibt auf einer Zeile. Wenn nur ein Teil sichtbar ist, erweitern Sie den Panel oder scrollen horizontal. Um die Beschreibung zu bearbeiten, klicken Sie das Feld zweimal, geben Sie den Text ein und drücken **Enter**. Die Werte der Strategieparameter bleiben unverändert.

## Wie man eine Idee an Kopien testet

1. Im Ordner **Rücktest** finden Sie das angehaltene Diagramm **Sma**. Klicken Sie mit der rechten Maustaste darauf und wählen Sie **Kopieren**.
2. Wählen Sie im Kontextmenü der neuen Zeile **Umbenennen** aus, geben Sie **SMA Probe** ein und drücken Sie **Enter**. Überprüfen Sie den Namen in der Liste und auf der Editor-Registerkarte.

![Neue Strategiekopie im Strategiebaum für historische Tests](../../../images/designer-strategy-copy.png)

3. Wählen Sie auf der Registerkarte der Kopie den oberen gleitenden Durchschnitt und ändern Sie die Periode von 20 auf 15. Öffnen Sie das Originaldiagramm und wählen Sie denselben Indikator. Seine Periode muss weiterhin 20 betragen.
4. Um die Testversion zu entfernen, suchen Sie nach dem Wort **Probe**. Vergleichen Sie die hervorgehobene Zeile mit dem Tabheader und wählen Sie aus dem Kontextmenü dieser Zeile **Löschen**. Drücken Sie **Esc** und überprüfen Sie, dass das ursprüngliche Diagramm erhalten bleibt.

## Was wird in den Ordner gespeichert

| Ordner | Was Sie dort tun können |
| --- | --- |
| **Rücktest** | Eine Strategie [aus Blöcken](../strategies/using_visual_designer.md), [mit Code](../strategies/using_code.md) oder [eine Bibliothek zu laden](../strategies/using_dll.md) erstellen. |
| **Handel** | [Kopie für den Handel](../live_execution/getting_started.md) öffnen, Instrument und Portfolio prüfen und die Strategie starten oder stoppen. |
| **Eigene Elemente** | Assemble [zusammengesetzter Block](../strategies/using_visual_designer/composite_elements.md). Es wird in der entsprechenden Palette-Gruppe angezeigt. Mehrere Instanzen des Blocks können auf einem einzelnen Diagramm mit unterschiedlichen Parametern verwendet werden. |
| **Indikatoren** | Ein [Indikator im Editor](../strategies/using_code/csharp/create_own_indicator.md) erstellen oder eine DLL [laden](../strategies/using_dll/create_element_and_indicator.md). Um ihn auf einem Diagramm zu verwenden, wählen Sie seinen Typ in den Einstellungen des Blocks [Indikator](../strategies/using_visual_designer/elements/common/indicator.md). |
| **Ferngesteuert** | Eine Strategie auf dem Server öffnen, starten oder beenden. Sie können eine Position für eine aktiv laufende Strategie schließen. |

## Wie ein Element hinzugefügt wird

Klicken Sie mit der rechten Maustaste auf den gewünschten Ordner und wählen Sie **Hinzufügen**. Für eine Strategie können Sie auch **Allgemein → Hinzufügen → Strategie** wählen. Die verfügbaren Registerkarten hängen von der Elementart ab. Zum Beispiel enthält ein Indikator die Registerkarten Code und DLL.

    ![Auswahl der Methode zum Erstellen einer Strategie](../../../images/designer-panel-circuits-04.png)

Wenn der **DLL**-Button auf der **OK**-Registerkarte nicht verfügbar ist, lesen Sie die Nachricht unter den Registerkarten. Stellen Sie sicher, dass die Bibliothek geladen ist und den entsprechenden Typ enthält.

## Siehe auch

[Protokoll-Panel](logs.md)
