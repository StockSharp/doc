# Konverter

![Konverter Bildschirmfoto](../../../../../../images/designer-converter-00.png)

Der Würfel wird verwendet, um komplexe Objekte in einfache Datentypen umzuwandeln. So können Sie beispielsweise den Wert des Preisschritts für ein Instrument abrufen.

### Eingehende Anschlüsse

- **Beliebige Daten** - ein bestimmter Typ komplexer Objekte, die empfangen werden.

### Ausgehende Anschlüsse

- **Beliebige Daten** - der Wert der ausgewählten Eigenschaft für das empfangene Objekt.

### Parameter

- **Datentyp** - der Typ der Eingabedaten. Der Typ des Eingabeparameters hängt vom ausgewählten Wert ab.
- **Eigenschaft** – der Baum der Eigenschaften des ausgewählten Typs, die am Ausgang des Würfels abgerufen werden können. Der Satz verfügbarer Eigenschaften hängt vom ausgewählten Datentyp ab und erscheint erst nach Auswahl des erforderlichen Datentyps.

## Runden Sie den Preis auf die Tickgröße des Instruments

Der Konverter extrahiert den Handelspreis und den Instrumentenschritt. Wenn der Schritt 0,01 beträgt, liegt der Preis 305,235 zwischen zwei akzeptablen Werten. Für praktische Zwecke wird der Kaufpreis abgerundet auf 305,23 und der Verkaufspreis aufgerundet auf 305,24. Zunächst wird der Wert durch den Schritt geteilt, in die erforderliche Richtung gerundet und anschließend wieder multipliziert. Die Anzahl der angezeigten Ziffern beeinflusst nur das Erscheinungsbild der Zahl.

![Verkaufspreis auf die nächste Preisstufe aufrunden](../../../../../../images/designer-price-step.png)
