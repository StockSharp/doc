# Sicherung

[S#](../../api.md) stellt Funktionen zum Sichern heruntergeladener Daten im Cloud-Speicher [Amazon Web Services (AWS)](https://aws.amazon.com/s3/) bereit.

Für Backups muss ein AWS-Konto erstellt und konfiguriert werden. Danach wird die "Backup-Aufgabe" erstellt und konfiguriert.

## Was zu einem Backup zu inkludieren ist

Klären Sie, was wiederhergestellt werden muss. Um zwei Tage Kerzedaten zu übertragen, müssen die Verzeichnisstruktur aus dem Wurzelverzeichnis des Datenordners bis zu den Verzeichnissen, die jeweils zu den einzelnen Tagen gehören, erhalten bleiben. Dateien mit dem gleichen Namen aus verschiedenen Tagen dürfen nicht in ein gemeinsames Verzeichnis kombiniert werden. Notieren Sie für jede Datei den Code mit dem Handelsplatz, Intervall, Format, Größe und Prüfsumme.

Marktdatenkopien übernehmen die Quellkonfigurationen und Arbeitsplatzkonfigurationen nicht automatisch. Prüfen Sie sie [in einem separaten Ordner](backup/recovery.md), bevor die Arbeitsplatzdateien ersetzt werden.

## Empfohlene Inhalte

[Einrichtung](backup/setup.md)

[Hydra-Einstellungen](backup/hydra_settings.md)

[Wiederherstellung](backup/recovery.md)
