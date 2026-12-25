# Reemplazar una orden

![Designer Mover aplicaciones 00](../../../../../../images/designer-moving-applications-00.png)

Este bloque se usa para modificar una orden de un instrumento.

### Conectores de entrada

- **Activador** - señal que determina cuándo mover una orden.
- **Orden** - orden que se modificará.
- **Precio** - valor numérico del nuevo precio.
- **Volumen** - valor numérico del nuevo volumen.

### Conectores de salida

- **Orden** - orden modificada, que puede usarse para obtener sus transacciones mediante el elemento **Transacciones por orden** y para mostrarla en el gráfico usando el bloque **Panel de gráfico**.
- **Error** - error al mover la orden.
- **Operación** - operación de la orden colocada.

Parámetros

- **Precio cero** – un precio cero registra una orden de mercado.

## Cambiar el precio y la cantidad pendiente

En el panel busque **Reemplazo de orden**. Envíe la orden activa original y un nuevo precio. En primer lugar, pase antes de enviar y verifique la cantidad restante. Una vez recibido la respuesta, compara el estado de la orden anterior con los parámetros de la nueva orden. Si la orden original ya ha sido completamente ejecutada antes de que se reciba el comando, no se requiere ninguna acción adicional.

En un escenario separado, establezca un nuevo volumen de 2 y un precio de 330. Verifique el número de orden y el precio real de su propia operación. El soporte para la modificación de una transacción depende de la conexión y de la sección.

![Orden original y nuevo precio límite en el esquema](../../../../../../images/designer-replace-order.png)

## Véase también

[Cancelar orden](cancel.md)
