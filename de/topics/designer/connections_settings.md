# Verbindungseinstellungen

## Testen Sie die Verbindung an einem Demo-Konto

Um eine Verbindung zu testen, öffnen Sie die **Allgemein**-Registerkarte, klicken Sie auf die Pfeilzeichen neben **Verbinden** und wählen Sie **Verbindungseinstellungen**. Fügen Sie **Binance** hinzu, aktivieren Sie **Demomodus** und wählen Sie ausschließlich **Terminkontrakte**. Das Öffnen des Links zum Demo-Konto und die Aktivierung des Demo-Modus sind getrennte Aktionen. Ein historischer Datensatz kann eine Handelsverbindung nicht testen.

Klicken Sie auf **Überprüfen**, wenn die Felder leer sind. Unten im Formular werden fehlende Parameternamen angezeigt. Geben Sie den Schlüssel und Geheimnis speziell für die Demo-Umgebung ein und überprüfen Sie erneut. Speichern Sie die Parameter und klicken Sie separat auf **Verbinden**. Prüfen Sie den Status am unteren Rand des Fensters und das Erscheinen des Befehls **Trennen**. Die Ausführung der Strategie zum Überprüfen der Verbindung ist nicht erforderlich.

![Binance-Terminmarkt im Designer ausgewählt](../../images/designer-demo-sections.png)

1. Wenn Sie auf den Pfeil neben der Schaltfläche **Verbinden** ![Designer Symbolleiste für den Schnellzugriff 00](../../images/designer-quick-access-toolbar-00.png) klicken, erscheint die Schaltfläche **Verbindungseinstellungen**:

![Designer Verbindungseinstellungen 00](../../images/designer-connection-settings-00.png)

2. Wenn Sie auf die Schaltfläche **Verbindungseinstellungen** klicken, öffnet sich das Fenster **Verbindungseinstellungen**, das in 3 Bereiche unterteilt ist:

![Designer Verbindungseinstellungen 01](../../images/designer-connection-settings-01.png)

3. Ein Klick auf die Schaltfläche ![Designer Verbindungseinstellungen 02](../../images/designer-connection-settings-02.png) aktiviert die Dropdown-Liste der unterstützten Connectors. Die ausgewählten Connectors werden im Bereich Nr. 1 angezeigt. Die Schaltfläche ![Designer Verbindungseinstellungen 03](../../images/designer-connection-settings-03.png) entfernt den ausgewählten Connector. Aktivieren Sie in der ersten Spalte von Bereich 1 die Connectors, die beim Klicken auf **Verbinden** gestartet werden sollen ![Designer Verbindungseinstellungen 04](../../images/designer-connection-settings-04.png).

Die Felder **Marktdaten** und **Ausführungen** zeigen, ob der Connector Marktdaten und die Arbeit mit Orders unterstützt.

4. Wenn das Kontrollkästchen **Automatisch verbinden** ausgewählt ist, verbindet sich die Verbindung automatisch beim Start von [Designer](../designer.md).

5. Bereich 2 zeigt die Einstellungen des ausgewählten Connectors. Die verfügbaren Optionen finden Sie unter [Connector-Einstellungen](connections_settings/connectors_settings.md).

  > [!IMPORTANT]
  > **Erweiterte Einstellungen** werden nur in besonderen Fällen benötigt; ihre Änderung wird nicht empfohlen.

6. Klicken Sie auf **Überprüfen**, um den ausgewählten Connector zu testen. Das Ergebnis erscheint unten im Fenster mit den Verbindungseinstellungen.

![Designer Verbindungseinstellungen 10](../../images/designer-connection-settings-10.png)

7. Bereich 3 zeigt die Nachrichtentypen, die der Connector empfangen oder senden kann. Aktivieren Sie die Kontrollkästchen für die benötigten Typen.

![Designer Verbindungseinstellungen 11](../../images/designer-connection-settings-11.png)

8. Ein Klick auf die Schaltfläche **Netzwerkeinstellungen** öffnet das Fenster **Proxyserver-Einstellungen**:

![Designer Verbindungseinstellungen 13](../../images/designer-connection-settings-13.png)

## Empfohlene Inhalte

[Strategie-Dashboard](live_execution/strategies_dashboard.md)
