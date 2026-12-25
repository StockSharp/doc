# Benachrichtigung

![Benachrichtigung Bildschirmfoto](../../../../../../images/designer-notice-00.png)

Block sendt eine Benachrichtigung, wenn Daten an seinen Eingangsanschluss arrive. Der Wert wird über `ToString` in eine Zeichenkette umgewandelt. Sie können einen [Variable](../data_sources/variable.md) verbinden, um einen konstanten Text zu senden, Handels- oder Kerzenströme anhängen, um ihre Beschreibungen zu erhalten, oder den [Zeichenfolgenformatierer](string_format.md) und den [Verkettung von Zeichenfolgen](string_concat.md) Block verwenden, um eine benutzerdefinierte Nachricht vorzubereiten.

### Eingehende Anschlüsse

- **Nachricht** - zu sendende Daten. Jeder Wert wird akzeptiert und in eine Zeichenfolge umgewandelt.

### Parameter

- **Typ** - wie die Nachricht gesendet wird: per Ton, als Popup-Fenster, in eine Protokolldatei oder an Telegram. Die Möglichkeiten sind im Abschnitt [Benachrichtigungen](../../../../../terminal/notifications.md) beschrieben.
- **Telegram** - Kanal für Telegram-Benachrichtigungen.
- **Kopfzeile** - die Überschrift der Nachricht.

## Testbenachrichtigungen an historische Daten

Für eine lokale Testphase wählen Sie einen Protokolleingang aus und legen einen erkennbaren Header fest, beispielsweise **Tickprüfung**. Öffnen Sie **Protokolle** und aktivieren Sie Warnungen. Vergleichen Sie den Zeitstempel der Log-Zeile mit dem Zeitstempel des Marktevents im Nachrichtentext. Vorherige Protokollierungen werden bei einem anschließenden Neustart beibehalten.

Um eine einzelne Nachricht anstelle einer Benachrichtigung pro Tick anzuzeigen, wird der Auslöser über [Kennzeichen](../common/flag.md) übersprungen. Die Aktivierung der Bedingung kann durch die Prüfung des Protokolteintrags überprüft werden. Die externe Lieferung wird durch diesen Test nicht überprüft.

![Benachrichtigung aus dem Diagramm versenden](../../../../../../images/designer-alert-log.png)

## Empfohlene Inhalte

[Zeichenkettenformatierung](string_format.md)
[Zeichenkettenverkettung](string_concat.md)
[Benachrichtigungen](../../../../../terminal/notifications.md)
