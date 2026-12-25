# Massenstornierung von Orders

![Massenstornierung von Orders Bildschirmfoto](../../../../../../images/designer-mass-cancellations-00.png)

Dieser Block wird verwendet, um alle Orders für ein Instrument zu stornieren.

### Eingehende Anschlüsse

- **Auslöser** - das Signal, das bestimmt, wann Orders storniert werden müssen.
- **Portfolio** - das Portfolio, für das alle Orders storniert werden sollen.
- **Handelsinstrument** - das Instrument, für das alle Orders storniert werden sollen.

### Ausgehende Anschlüsse

- **Ergebnis** - ein Flag, das den Erfolg des Vorgangs signalisiert.

### Parameter

- **Richtung** - die Richtung der zu stornierenden Orders (Kauf oder Verkauf); dient als Stornierungssignal für die Order.

## Filterung nach Orderseite überprüfen

Erstellen Sie aktive Kauf- und Verkaufsorders aus einer Strategie im Emulator. Wählen Sie ausschließlich Kauforders aus. Solange die Strategie läuft, vergleichen Sie den Zustand beider Zeilen. Der Verkaufsorder muss aktiv bleiben. Überprüfen Sie Ihre Orders innerhalb der ausgewählten Instrumente und des Portfolios.

Fordern Sie erneut die Stornierung der Verkaufsorders an, während zwei Kauforders aktiv sind. Die Anfrage kann auch ohne passende Orders erfolgreich sein. Vergleichen Sie die Tabelle vor und nach der Anfrage, um die Zahl der stornierten Orders zu ermitteln. Eine abgelehnte Stornierung liefert eine negative Antwort.

![Aufträge vor der Sammelstornierung nach Seite filtern](../../../../../../images/designer-cancel-side.png)

## Siehe auch

[Orderregistrierung](register.md)
