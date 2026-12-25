# Cancelación de orden

![Captura de Cancelación de orden](../../../../../../images/designer-cancellations-00.png)

Este bloque se usa para cancelar una orden de un instrumento.

### Conectores de entrada

- **Activador** – evento que activa la cancelación de la orden.
- **Orden** – señal usada para determinar el momento en que una orden debe cancelarse.

### Conectores de salida

- **Orden** – orden cancelada, que puede usarse para recuperar sus transacciones mediante el elemento **Transacciones**, así como para mostrarla en el gráfico usando el bloque **Panel de gráfico**.
- **Error** – error al cancelar la orden (por ejemplo, la orden ya se ejecutó o se canceló anteriormente).

## Cómo cancelar solo una de dos órdenes

En entrada **Orden** se pasa un objeto proveniente de la salida de la primera [registración](register.md), y en disparador — el evento de cancelación. Durante la pausa, se comparan los números de secuencia, precios y cantidades restantes de ambas órdenes. Se repite con la segunda registración. Para órdenes ya inactivas, no se envía una nueva cancelación. En este caso, no se espera por la segunda confirmación de cancelación.

![Cancelar una orden mediante el enlace al bloque de registro](../../../../../../images/designer-cancel-one.png)

## Véase también

[Cancelación masiva de órdenes](mass_cancel.md)
