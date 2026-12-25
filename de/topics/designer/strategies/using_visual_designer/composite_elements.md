# Zusammengesetzte Elemente

## Welche Eingaben, Ausgaben und Eigenschaften sieht der Strategie-Autor?

Öffnen Sie **Allgemein → Hinzufügen → Eigene Elemente → Diagramm**. Erstellen Sie zwei Zweige zum Vergleich der aktuellen Werte mit denen der vorherigen Kerze. Für jeden inneren Block entscheiden Sie unabhängig davon, was extern ausgegeben wird.

1. In **Erweiterte Einstellungen → Allgemein**, aktivieren Sie **Sockets** für die Quellen der beiden Linien sowie für das endgültige **UND**. Äußere Ausgangsanschlüsse dieser Elemente erscheinen. Der dynamische Eingang kann einen zusätzlichen Freiheitsanpassungsanschluss besitzen.
2. Im Vergleich zwischen **Jetzt** und **Zuvor** aktivieren Sie **Parameter**, damit Operatoren in der Strategie verändert werden können. Deaktivieren Sie das Flag für vorherige Werte von Hilfsgrößen.
3. Speichern Sie das Element und fügen Sie es der Strategie aus der Palette hinzu. Überprüfen Sie die Namen der externen Anschlüsse und die Eigenschaften jeder Instanz.

![Anschlüsse und Parameter eines zusammengesetzten Blocks freigeben](../../../../images/designer-composite-ports.png)

Beim Zusammenstellen von Schemas gibt es häufig Elementgruppen, die eine vollständige Funktionalität bilden und in verschiedenen Schemas oder mehrfach in einem Schema mit unterschiedlichen Eigenschaftswerten verwendet werden können. Solche Elementgruppen können in ein eigenes zusammengesetztes Element ausgelagert werden, das anschließend wie jeder gewöhnliche Würfel verwendet wird.

Ein zusammengesetztes Element ist ein gewöhnliches Schema, das wie jedes Strategieschema gespeichert, geladen und bearbeitet wird.

Das Kontrollkästchen **Anschlüsse** bestimmt, welche Anschlüsse nach außen sichtbar sind. Über **Parameter** legen Sie fest, welche Eigenschaften der Instanz verfügbar sind. Prüfen Sie beide Einstellungen für jedes interne Element.

Wir betrachten die Verwendung zusammengesetzter Elemente am Beispiel der Strategie für die Kreuzung gleitender Durchschnitte, die die mehrfache Verwendung des zusammengesetzten Elements [Kreuzung](elements/common/crossing.md) zeigt. Die Strategie kann eine Long-Position eröffnen, wenn der kurze gleitende Durchschnitt den langen von unten nach oben kreuzt, und eine Short-Position, wenn der kurze gleitende Durchschnitt den langen von oben nach unten kreuzt. Das Schema des Teils der Strategie zur Kreuzung gleitender Durchschnitte, in dem der Kreuzungszeitpunkt bestimmt wird, ist in der folgenden Abbildung dargestellt:

![Designer Erstellen zusammengesetzter Elemente 00](../../../../images/designer-creating-composite-elements-00.png)

Da sich die Kreuzung gleitender Durchschnitte nur in ihrer möglichen Richtung unterscheidet (der kurze gleitende Durchschnitt kreuzt von oben nach unten oder von unten nach oben), kann der Teil des Schemas, der den Kreuzungszeitpunkt bestimmt, in ein separates zusammengesetztes Element ausgelagert werden. Wenn Sie dieses Element zum Schema hinzufügen, geben Sie die Eigenschaften an, die den Algorithmus der Kreuzung gleitender Durchschnitte definieren. Das Schema des zusammengesetzten Elements, mit dem die Kreuzung bestimmt wird, ist in der folgenden Abbildung dargestellt:

![Designer Kreuzung 01](../../../../images/designer-crossing-01.png)

Das Diagramm des zusammengesetzten Elements besteht aus einfachen Elementen und basiert darauf, die aktuellen Werte (Prev In 1 und Prev In 2) zu merken und die Paare aus aktuellen (CurrComparison) und vorherigen (PrevComparison) Werten miteinander zu vergleichen. Da jeder der Eingangswerte in zwei Elementen des Diagramms verwendet wird, werden die Elemente [Kombination](elements/common/combination.md) (In 1, In 2) am Eingang des zusammengesetzten Elements platziert. Sie erlauben es, einen Eingang auf zwei Elemente aufzuteilen und den Eingangswert an die Elemente [Vergleich](elements/common/comparison.md) und [Vorheriger Wert](elements/common/prev_value.md) weiterzugeben. Wenn ein neuer Wert am Eingang eintrifft, werden die aktuellen Werte verglichen und ein neuer Wert an das Element [Vorheriger Wert](elements/common/prev_value.md) übergeben, aus dem der vorherige Wert für den aktuellen Eingang weitergegeben wird. Danach werden die vorherigen Werte verglichen. Wenn beide Bedingungen erfüllt sind, was mit der And [Logische Bedingung](elements/common/logical_condition.md) geprüft wird, wird der Wert des gesetzten Flags an den Ausgang des zusammengesetzten Elements übergeben und kann als Auslöser für weitere Aktionen verwendet werden.

Für die Würfel CurrComparison und PrevComparison ist das Flag **Parameter** der Eigenschaftsgruppe **Allgemein** gesetzt. Daher wurden die Eigenschaften dieser Würfel in die Eigenschaften des zusammengesetzten Elements [Kreuzung](elements/common/crossing.md) übernommen, die später bei der Verwendung des zusammengesetzten Elements im Strategieschema angegeben werden.

![Designer Kreuzung 00](../../../../images/designer-crossing-00.png)

## Ein Vorlage aktualisieren und die Einstellungen im Diagramm beibehalten

Zwei Instanzen hinzufügen. Bei der ersten ändern Sie **Jetzt** von `>=` auf `>`. Prüfen Sie das ursprüngliche Element und die zweite Instanz. Danach setzen Sie in der Vorlage **Jetzt** auf `>` und **Zuvor** auf `<=`. Fügen Sie eine dritte Instanz aus der Palette hinzu, um deren Anfangswerte zu sehen.

Bestehende Instanzen können ihre Einstellungen speichern. Prüfen Sie die Operatoren für jede, entfernen Sie den Testblock und [exportieren Sie das Diagramm mit Abhängigkeiten](../../export_import/export.md). Die Importierung in ein separates Profil zeigt, ob eine einzelne Datei ausreicht, um den Transfer abzubilden.

![Zwei Werte in aufeinanderfolgenden Kerzen vergleichen](../../../../images/designer-composite-instance.png)

## Empfohlene Inhalte

[Kerzen im Chart anzeigen](schema_samples/display_candles_on_chart.md)
