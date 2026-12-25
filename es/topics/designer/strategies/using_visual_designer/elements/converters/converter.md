# Convertidor

![Captura de Convertidor](../../../../../../images/designer-converter-00.png)

El cubo se usa para convertir objetos complejos en tipos de datos simples. Por ejemplo, permite obtener el valor del paso de precio de un instrumento.

### Conectores de entrada

- **Cualquier dato** - cierto tipo de objetos complejos que se reciben.

### Conectores de salida

- **Cualquier dato** - valor de la propiedad seleccionada para el objeto recibido.

### Parámetros

- **Tipo de datos** - tipo de datos que se introducirá. El tipo del parámetro de entrada depende del valor seleccionado.
- **Propiedad** – árbol de propiedades del tipo seleccionado que puede obtenerse en la salida del cubo. El conjunto de propiedades disponibles depende del tipo de dato seleccionado y aparece solo después de seleccionar el tipo de dato requerido.

## Redondear el precio al tamaño de tick del instrumento

El convertidor extrae el precio de la operación y el paso del instrumento. Si el paso es 0,01, el precio 305,235 se encuentra entre dos niveles aceptables. Para fines prácticos, redondee la compra hacia abajo a 305,23 y la venta hacia arriba a 305,24. En primer lugar, divida el valor entre el paso, redondéelo en la dirección requerida y multiplíquelo de nuevo. El número de dígitos mostrados solo afecta la apariencia del número.

![Redondeo del precio de venta al siguiente incremento válido](../../../../../../images/designer-price-step.png)
