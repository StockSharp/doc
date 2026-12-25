# Concatenación de cadenas

![Captura de Concatenación de cadenas](../../../../../../images/designer-string-concat-00.png)

Bloque combina varios valores de entrada en una cadena de texto única según un modelo con marcadores en llaves curvas. Se crea un conector de entrada para cada nombre único hasta el primer punto. Las propiedades anidadas pueden accederse mediante un punto, y se puede especificar un formato después de una coma.

### Conectores de entrada

- Se crean dinámicamente a partir de nombres de marcadores. Cada conector acepta datos de cualquier tipo.

### Conectores de salida

- **Texto** – cadena concatenada y formateada.

### Parámetros

- **Plantilla** – plantilla de concatenación y formateo de cadenas. Editar la plantilla
  actualiza la lista de conectores de entrada.

### Ejemplos

- La plantilla `Price: {price:0.00}, Qty: {qty}` con `price = 10.5` y `qty = 2`
  produce `Price: 10.50, Qty: 2`.
- La plantilla `{time:HH:mm:ss} - {trade.Price}` con conectores `time` y `trade`
  (`trade.Price = 100`) produce `09:15:00 - 100`.
- La plantilla `{side} {volume} @ {trade.Price}` con conectores `side = Buy`,
  `volume = 1`, `trade.Price = 100` produce `Buy 1 @ 100`.

## Dos propiedades de una entrada

Empiece con `{t.Price} × {t.Volume}`. Ambas referencias empiezan por `t`, por lo que el bloque tiene una sola entrada. Conecte el tick a esa entrada. Añada `{s}` a la plantilla para crear una segunda entrada para una cadena ya preparada. Use nombres breves con letras latinas.

Si todos los campos provienen de un objeto, un [formateador de cadena](string_format.md) será suficiente. En la salida, compara el número con la marca original, especialmente si el volumen es fraccionario.

![Ajustes de concatenación y plantilla de mensaje](../../../../../../images/designer-message-template.png)

## Contenido recomendado

[Formato de cadena](string_format.md)
[Notificación](notification.md)
