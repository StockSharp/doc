# Kombination

![Kombination Bildschirmfoto](../../../../../../images/designer-association-00.png)

Der Würfel wird verwendet, um gleichartige Daten aus verschiedenen Würfeln in einem Ausgangsparameter zusammenzuführen und an ein anderes Element weiterzugeben oder um empfangene Daten auf mehrere Elemente aufzuteilen.

## Eingehende Anschlüsse

- **Beliebige Daten** - gibt den Typ der empfangenen und weitergegebenen Daten an.

## Ausgehende Anschlüsse

- **Beliebige Daten** - gibt den Typ der empfangenen und weitergegebenen Daten an.

## Parameter

- **Typ** - gibt den Typ der empfangenen und weitergegebenen Daten an.

## Wann sind unterschiedliche Eingaben erforderlich?

Für den allgemeinen Fluss legen Sie den Typ **Indikatorwert** fest und verbinden beide Durchschnitte mit einem einzigen Eingang. Jeder eingehende Wert erzeugt dabei einen separaten Ereignis. Wenn zwei Linien verglichen werden müssen, werden sie an getrennte Eingänge [Vergleich](comparison.md) weitergeleitet. Wenn Werte zeitlich ausgerichtet werden müssen, verwenden Sie [Synchronisation](sync.md).

## Empfohlene Inhalte

[Vergleich](comparison.md)
