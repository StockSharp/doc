# Erste Schritte

## Prüfung von zwei Datenstores

In **Marktdaten**, fügen Sie lokale Speicherung hinzu und wählen Sie den Stammpfad. Führen Sie die Prüfung durch, speichern Sie das Protokoll, geben Sie den Formattyp an und wählen Sie ein Datum im Kalender aus. Wiederholen Sie dies mit dem zweiten Ordner. Bei Wechseln überwachen Sie den Pfad in den Einstellungen.

Vergleichen Sie den Code mit dem Handelsplatz, dem Intervall, der ersten und letzten Kerze, dann Preisen und Volumen zu allen übereinstimmenden Zeiten. Ein leerer Kalender nach einem Ordnerwechsel deutet oft darauf hin, dass eine andere Formatierung oder eine andere Verzeichnissebene ausgewählt wurde.

![Lokale Speichereinstellungen vor dem Speichern](../../../images/designer-storage-check.png)

Um einen Speicher für historische Daten zu erstellen, klicken Sie im Tab **Marktdaten** auf die Schaltfläche ![Designer Erstellen eines Repositorys historischer Daten 00](../../../images/designer-creating-repository-of-historical-data-00.png). Klicken Sie auf ![Designer Erstellen eines Repositorys historischer Daten 01](../../../images/designer-creating-repository-of-historical-data-01.png), um die aktuellen Speicherparameter zu ändern. Klicken Sie auf ![Designer Erstellen eines Repositorys historischer Daten 02](../../../images/designer-creating-repository-of-historical-data-02.png), um den aktuellen Speicher aus der Liste der Speicher zu löschen.

![Designer Erstellen eines Repositorys historischer Daten 03](../../../images/designer-creating-repository-of-historical-data-03.png)

Der Speicher für historische Daten kann lokal oder remote sein.

Lokaler Speicher - alle Daten werden auf dem lokalen Computer gespeichert. Um lokalen Speicher einzurichten, reicht es aus, den Pfad zum Ordner mit den gespeicherten Daten anzugeben.

Remote-Speicher kann sich auf einem anderen Computer befinden. Zur Konfiguration geben Sie die Adresse des Remote-Speichers sowie bei Bedarf Login und Passwort an.

Sie können den Remote-Speicher auf einem lokalen Computer reproduzieren, indem Sie die Software [Hydra](../../hydra.md) (Codename Hydra) verwenden. Sie ist für das automatische Laden von Marktdaten (Instrumente, Kerzen, Tick-Trades, Orderbücher usw.) aus verschiedenen Quellen und deren Speicherung im lokalen Speicher ausgelegt. Schalten Sie [Hydra](../../hydra.md) dazu in den Servermodus.

![Designer Erstellen eines Repositorys historischer Daten 04](../../../images/designer-creating-repository-of-historical-data-04.png)

Erstellen Sie danach im [Designer](../../designer.md) einen neuen Speicher, indem Sie auf die Schaltfläche ![Designer Erstellen eines Repositorys historischer Daten 00](../../../images/designer-creating-repository-of-historical-data-00.png) klicken. Geben Sie in den Speichereinstellungen im Adressfeld "net.tcp:\/\/localhost:8000" an. Klicken Sie auf OK. Wenn Sie [Hydra](../../hydra.md) als Remote-Speicher verwenden, vergessen Sie nicht, dass [Hydra](../../hydra.md) gestartet und entsprechend konfiguriert sein muss.

![Designer Erstellen eines Repositorys historischer Daten 05](../../../images/designer-creating-repository-of-historical-data-05.png)

Nachdem ein neuer Speicher hinzugefügt wurde, kann er in der Dropdown-Liste **Speicher** ausgewählt werden.

![Designer Erstellen eines Repositorys historischer Daten 06](../../../images/designer-creating-repository-of-historical-data-06.png)

Außerdem müssen Sie das Format der Speicherdateien auswählen: BIN oder CSV. Daten können in zwei Formaten gespeichert werden: im speziellen binären BIN-Format, das die maximale Komprimierung bietet, oder im Textformat CSV, das für die Datenanalyse in anderen Programmen praktisch ist. Das BIN-Format ist vorzuziehen, wenn Speicherplatz gespart werden muss. Das CSV-Format ist vorzuziehen, wenn Daten manuell angepasst werden müssen. CSV lässt sich leicht mit Standard-Notepad, MS Excel usw. bearbeiten.

## Empfohlene Inhalte

[Instrumente herunterladen](download_instruments.md)
