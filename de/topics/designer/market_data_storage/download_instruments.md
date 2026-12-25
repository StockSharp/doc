# Instrumente herunterladen

Ein Klick auf die Schaltfläche **Instrumente herunterladen** ![Instrumente herunterladen](../../../images/designer-download-instruments-button.png) öffnet das Fenster **Instrumente herunterladen**. Um ein Instrument herunterzuladen, geben Sie den Instrumentcode ein oder wählen das Flag **Alle**, wählen die Datenquelle aus und klicken auf **OK**. [Designer](../../designer.md) beginnt mit der Suche nach Instrumenten in der ausgewählten Quelle. Alle gefundenen Instrumente werden der Instrumentliste im Panel **Alle Instrumente** hinzugefügt. Wenn Storage als Quelle ausgewählt ist und bereits heruntergeladene Instrumente enthält, findet [Designer](../../designer.md) alle in diesem Speicher verfügbaren Instrumente. Das kann nützlich sein, wenn die Historie für ein Instrument bereits heruntergeladen und in den Speicherordner kopiert wurde. Standardmäßig verwendet [Designer](../../designer.md) seinen eigenen Speicher. Wenn Sie Daten in einem anderen Ordner gespeichert haben, achten Sie daher auf den Speicherpfad und das Datenformat (bin oder csv).

![Designer Tools herunterladen 00](../../../images/designer-download-instruments-00.png)

Ein Klick auf die Schaltfläche **Verbindung hinzufügen** öffnet das Fenster [Verbindungseinstellungen](../connections_settings.md).

## Überprüfen Sie, ob die Instrumentendetails gespeichert wurden

In **Marktdaten**, wählen Sie die Verbindung aus und geben Sie den Instrumentencode an, beispielsweise `BTCUSDT`. Prüfen Sie das Diagramm und den Handelsplatz. Für einen Spot-Paar im Beispiel wird `BTCUSDT@BNB` verwendet. Speichern Sie das gefundenes Instrument und notieren Sie den Preisstep, Schritt und die Mindestmenge.

Verbinden Sie die Datenquelle ab, öffnen Sie die Anwendung mit der automatischen Verbindung deaktiviert und suchen Sie die vollständige Instrument-ID in der lokalen Liste. Ein zweiter Suchvorgang liefert möglicherweise keine neuen Einträge, wenn das Instrument bereits in der Liste enthalten ist.

![Über die Verbindung gefundene Instrumente](../../../images/designer-lookup-result.png)

## Siehe auch

[Instrument erstellen](create_instrument.md)
