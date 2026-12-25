# Kreuzung

Platzieren Sie die erste Zeile auf **Oben**, die zweite auf **Nach unten**. Der Block verfolgt den Wechsel der Reihenfolge zweier vergleichbarer Werte. Auf der Ausgabe erscheint das **Flagge**-Ereignis nur bei einem Übergang.

| Im vorherigen Vergleich | Jetzt | Ereignis |
|---|---|---|
| Erstes unterhalb zweites | Erstes größer oder gleich zweitem | Wahr |
| Erstes größer oder gleich zweitem | Erstes kleiner als zweites | Falsch |
| Erstes liegt unter dem zweiten | Erstes bleibt unter dem zweiten | Kein Ereignis |
| Erstes ist größer oder gleich zweitem | Erstes bleibt größer oder gleich | Kegelevent |

Wenn die erste Linie von unten her annähert und mit der zweiten übereinstimmt, ist die Aufwärtsbewegung bereits erfolgt. Weitere Entwicklung erzeugt kein neues Ereignis. Bei der Bewegung von oben hinunter muss streng unterhalb abgebaut werden, um eine Abwärtsübertragung zu erreichen. Um die Position bei jeder Aktualisierung zu überprüfen, verwenden Sie [Vergleich](comparison.md).

![Zwei gleitende Durchschnitte an den Eingängen des Kreuzungsblocks](../../../../../../images/designer-crossing-inputs.png)

Siehe auch [Erstellen eines Komposit-Elements](../../composite_elements.md) und [Wertverzögerung](delay_value.md).
