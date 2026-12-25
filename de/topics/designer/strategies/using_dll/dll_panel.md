# DLL-Panel

Das DLL-Panel zeigt die Metainformationen einer .NET-Assembly an:

![DLL-Panel](../../../../images/designer-panel-dll-00.png)

Im Panel sehen Sie die Änderungszeit der Datei, ihre Version und ihren Pfad. Die Änderungszeit ist die einfachste Möglichkeit festzustellen, welche Assembly-Version von **Designer** verwendet wird.

Beim Neukompilieren der Assembly über ein [externes Programm](create_element_and_indicator.md) werden die Metadaten automatisch aktualisiert.

## Wie zwei Assemblys voneinander abzugrenzen

Die Versionnummer kann bei der Neukompilierung unverändert bleiben. Überprüfen Sie den vollständigen Pfad, die Änderungszeit, die Art und die Attribute aus der Quellcode-Datei selbst, beispielsweise den Quellnamen des Orderbuchs. Wenn das ursprüngliche Projekt DLLs in einen anderen Ordner ausgibt, wird das Panel weiterhin die zuvor ausgewählte Datei überwachen. Siehe [Einbinden einer Assembly](../using_dll.md).
