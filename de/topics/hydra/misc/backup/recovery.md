# Wiederherstellung

Sie können die Daten auf zwei Arten aus dem Speicher wiederherstellen:

- Gespeicherte Objekte aus der AWS-Konsole herunterladen. Klicken Sie dazu mit der rechten Maustaste auf das Objekt und wählen Sie im Kontextmenü **Herunterladen**.![Aws3 herunterladen](../../../../images/amazon-s3-download-backup.png)

  > [!TIP]
  > Mit dieser Methode können Sie jeweils nur ein Objekt (eine Datei) herunterladen.
- Die kostenlose Anwendung [S3 Browser](https://s3browser.com/) zum Herunterladen von Daten verwenden.

## Einzelnen Verzeichnis prüfen

1. Dateien in einen leeren Ordner wiederherstellen und die Verzeichnisstruktur beibehalten. Größen und Prüfsummen mit der Kopie vergleichen.
2. Geben Sie diesen Ordner als separaten Datenträger an. Falls kein Instrument-Profil im neuen Profil vorhanden ist, führen Sie die [Synchronisierung](../synchronization.md) durch.
3. Wählen Sie im Kerzenbereich den wiederhergestellten Speicherort, das Datenformat und das Kerzenintervall. Prüfen Sie beide Datumsangaben. Sortieren Sie die Zeitstempel auf- und absteigend und vergleichen Sie die erste und letzte Kerze mit den Originalen.

Für zwei vollständige Tage mit lückenlosen Fünf-Minuten-Kerzen erwarten Sie 576 verschiedene Eröffnungszeiten. Vergleichen Sie die Grenzen in derselben Zeitzone. Wählen Sie anschließend wieder Ihr bisheriges Speicherlaufwerk.
