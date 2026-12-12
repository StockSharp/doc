# Apps installieren und entfernen

Auf der Registerkarte **Anwendungen** in [Installer](../installer.md) können Sie ein Programm zusammen mit seinen Konnektoren installieren. Am Beispiel von [Hydra](../hydra.md) sehen Sie, wie Sie die Konnektoren auswählen und die Auswahl später ändern.

## Katalog

Unter **Installiert** stehen die Programme auf diesem Computer mit ihren Versionsnummern. Suchen Sie unter **Verfügbar** nach Hydra. Wenn Sie den Mauszeiger über einen Konnektor bewegen, erscheint der Link **Wie installiert man?**.

![Programmkatalog mit Installationsanleitung für Binance](../../images/installer-select-app.png)

Öffnen Sie neben **Verfügbar** das Menü am Trichtersymbol. Änderungen an den Kategorien wirken sich sofort aus. Mit **Alle** wählen Sie alle Kategorien aus, mit **Leeren** heben Sie die Auswahl auf. Bereits installierte Programme bleiben sichtbar.

![Auswahl der Kategorien für verfügbare Produkte](../../images/installer-category-filter.png)

## Lizenzvereinbarung

Falls nach der Anmeldung unten im Fenster die Lizenzvereinbarung erscheint, lesen Sie diese und bestätigen Sie Ihre Zustimmung mit dem Kontrollkästchen. Dies ist nur einmal erforderlich.

## Was mit einem Produkt geschehen soll

Bewegen Sie den Mauszeiger über Hydra und klicken Sie auf den Pfeil nach unten für **Installieren**. Sie können Aktionen für mehrere Programme vormerken. Ein erneuter Klick hebt die Auswahl auf. Klicken Sie auf **Fortsetzen**.

![Hydra ist zur Installation vorgemerkt](../../images/installer-download.png)

## Assistent

**1. Einstellungen prüfen.** Wählen Sie unter **Installationseinstellungen** für eine neue Installation einen leeren Ordner. Prüfen Sie die Version und entscheiden Sie, ob eine Verknüpfung erstellt werden soll.

**2. Konnektoren auswählen.** Sind für das Programm Erweiterungen verfügbar, sind unter **Plugins** zunächst alle ausgewählt. Entfernen Sie die Häkchen bei den nicht benötigten Konnektoren. Das Kästchen neben dem Gruppennamen schaltet die ganze Gruppe um. Eine Änderung bei FIX gilt für alle Gruppen, in denen FIX vorkommt.

![Auswahl von Binance, OKX, Plaza und FIX für Hydra](../../images/installer-installation-directory.png)

**3. Liste prüfen.** Klicken Sie auf **Nächster**. Im Beispiel sehen Sie die vier Konnektoren Binance, OKX, Plaza und FIX mit ihren Versionen. FIX ist nur einmal aufgeführt. Mit **Zurück** ändern Sie die Auswahl, mit **Ausführen** starten Sie die Installation.

![Installationsordner, Hydra-Version und vier ausgewählte Konnektoren](../../images/installer-installation-summary.png)

**4. Ergebnis prüfen.** Wenn Sie während der Installation auf **Zurück** oder **Schließen** klicken, müssen Sie den Abbruch bestätigen. Bei Erfolg sehen Sie ein grünes Häkchen und die installierten Komponenten. Mit **Schließen** kehren Sie zum Katalog zurück. Bei Fehlern öffnen Sie die [Protokolle](logs.md).

![Erfolgreiche Installation von Hydra und den ausgewählten Konnektoren](../../images/installer-installation-complete.png)

### Konnektoren nachträglich hinzufügen oder entfernen

Wählen Sie unter **Installiert** beim gewünschten Programm **Neu installieren** und klicken Sie auf **Fortsetzen**.

![Schaltfläche zur Neuinstallation in der Programmzeile](../../images/installer-repair-app.png)

Um nur die Erweiterungen zu ändern, entfernen Sie das oberste Häkchen für das Hauptprogramm. Wählen Sie neue Konnektoren aus und lassen Sie die weiterhin benötigten markiert. **Wenn Sie das Häkchen bei einem installierten Konnektor entfernen, wird er deinstalliert.** Im Beispiel kommt Bithumb zu den vier Konnektoren hinzu. Klicken Sie auf **Nächster**, prüfen Sie die Liste und wählen Sie **Ausführen**.

![Bithumb hinzufügen, ohne Hydra neu zu installieren](../../images/installer-change-connectors.png)

### Programm entfernen

Wählen Sie **Löschen** und dann **Fortsetzen**. Wenn der Assistent anbietet, den Datenordner zu löschen, lassen Sie das Kästchen frei, um Einstellungen und heruntergeladene Daten zu behalten. Prüfen Sie die Liste und klicken Sie auf **Ausführen**.

![Schaltfläche zum Entfernen des installierten Programms](../../images/installer-remove-app.png)

**[Videoanleitung ansehen](videos/install_and_remove_apps.md)**

## Empfohlene Inhalte

[Apps aktualisieren](update_apps.md)

[Protokolle](logs.md)
