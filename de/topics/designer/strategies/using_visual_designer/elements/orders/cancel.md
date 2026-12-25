# Orderstornierung

![Orderstornierung Bildschirmfoto](../../../../../../images/designer-cancellations-00.png)

Dieser Block wird verwendet, um eine Order für ein Instrument zu stornieren.

### Eingehende Anschlüsse

- **Auslöser** - das Ereignis, das die Orderstornierung auslöst.
- **Auftrag** - das Signal, mit dem bestimmt wird, wann eine Order storniert werden muss.

### Ausgehende Anschlüsse

- **Auftrag** - die stornierte Order, die verwendet werden kann, um über das Element **Transaktionen** Transaktionen dafür abzurufen und sie mit dem Block **Diagrammbereich** im Chart anzuzeigen.
- **Fehler** - ein Fehler beim Stornieren der Order (zum Beispiel, wenn die Order bereits früher ausgeführt oder storniert wurde).

## Wie man nur eine von zwei Orders storniert

Bei Eingang eines **Order** wird ein Objekt aus dem Ausgang der ersten [Registrierung](register.md) übergeben, und bei Auslösung wird die Ereignismeldung für die Stornierung übermittelt. Während der Pause werden die Sequenznummern, Preise und verbleibenden Mengen beider Orders miteinander verglichen. Der Vorgang wird mit der zweiten Registrierung wiederholt. Bei bereits inaktiven Orders wird keine neue Stornierung gesendet. In diesem Fall wird keine Wartezeit auf die zweite Bestätigung der Stornierung eingehalten.

![Einen einzelnen Auftrag über die Verbindung zum Eröffnungsblock stornieren](../../../../../../images/designer-cancel-one.png)

## Siehe auch

[Massenstornierung von Orders](mass_cancel.md)
