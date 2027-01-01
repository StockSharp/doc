# Einstellungen

[Hydra](../../hydra.md) kann gespeicherte Daten für mehrere Programme bereitstellen. In [Designer](../../designer.md) können Sie beispielsweise [einen entfernten Speicher einbinden](../../designer/market_data_storage/getting_started.md) und eine Strategie mit historischen Daten aus Hydra testen. Für eigene Clients siehe [API](../../api.md) und [Verbindung über FIX](fix_fast_connectivity.md).

Öffnen Sie **Server → Netzwerkeinstellungen**. Wählen Sie vor dem ersten Start das Protokoll und die Zugriffsart.

![Server → Netzwerkeinstellungen](../../../images/hydra-server-menu.png)

Legen Sie unter **Allgemein** das **Protokoll** und die **Autorisierung** fest. Die Abbildung zeigt SBE mit anonymem Zugriff. Um eigene Konten zu verwalten, wählen Sie **Benutzerdefiniert**. Die Gruppe **Autorisierung** enthält die Einstellungen für den Benutzerspeicher.

![Grundeinstellungen des Servers mit Protokoll und Autorisierung](../../../images/hydra-server.png)

Öffnen Sie **Erweiterte Einstellungen** und klappen Sie die Gruppe für SBE oder FIX auf, um die Adresse und die Sitzungsparameter festzulegen. Prüfen Sie Datenverzeichnis und Speicherformat. Wenn Sie eine Zeile auswählen, erscheint ihre Beschreibung unter der Tabelle.

## Grenzwerte für einzelne Anfragen

Unter **Limits** legen Sie fest, wie viele Datensätze eine Anfrage höchstens zurückgibt. Bei einer Obergrenze von 1.000 Kerzen liefert eine Anfrage nach 1.500 Kerzen höchstens 1.000. Fordern Sie den nächsten Teil der Historie separat an. Das Limit für **Ticks** gilt auch für Level 1. **Instrumente** begrenzt die Anzahl der Treffer einer einzelnen Suche.

![Grenzwerte pro Anfrage mit der Beschreibung der ausgewählten Zeile „Instrumente“](../../../images/hydra-server-limits.png)

## Benutzer

Klicken Sie auf **OK** und aktivieren Sie **Server → Servermodus**. Sobald der Server mit kontobasierter Autorisierung läuft, können Sie **Server → Benutzer** öffnen.

![Benutzer](../../../images/hydra-users.png)

Auf der linken Seite des Fensters befindet sich die Liste der Benutzer: **Hinzufügen** legt einen neuen an, **Löschen** entfernt den ausgewählten, **Speichern** schreibt die Änderungen. Rechts stehen die E-Mail-Adresse und das Passwort des ausgewählten Benutzers, die Adressen, von denen aus er sich verbinden darf, und seine Rechte: Jedes Recht wird mit einem Kontrollkästchen markiert, und **Alles auswählen** und **Alles abwählen** markieren alle auf einmal oder heben die Markierung auf.

Während der Server läuft, zeigt **Server → Abonnements** die Daten an, die die einzelnen verbundenen Clients angefordert haben.
