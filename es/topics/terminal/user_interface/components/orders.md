# Órdenes

El componente **Órdenes** es una tabla con órdenes que muestra información completa sobre todas las órdenes.

Encima de la tabla hay dos botones: **Cancelar** cancela la orden seleccionada y **Cancelar todas las órdenes**, todas las activas. Junto a ellos está la lista que elige qué órdenes mostrar en la tabla: todas, activas, ejecutadas o rechazadas.

![Terminal órdenes 00](../../../../images/terminal-orders-00.png)

Al hacer clic derecho sobre la orden, aparece un panel con el que puede registrar una nueva orden, cancelar o cambiar la orden seleccionada.

![Terminal Inicio rápido 04](../../../../images/terminal-quick-start-04.png)

Al hacer clic en el botón **Registro de orden**, aparece una ventana. Para registrar una nueva orden, rellénela y haga clic en **Enviar**.

![Terminal panel de órdenes 01](../../../../images/terminal-order-panel-01.png)

Al hacer clic en el botón **Modificar orden**, aparece una ventana. Para cambiar la orden, realice los cambios necesarios y haga clic en **Enviar**.

![Terminal panel de órdenes 02](../../../../images/terminal-order-panel-02.png)

## ¿Dónde se dirigió la orden?

Después de eliminar la orden, cambie el filtro de órdenes activas a todas y encuentre la fila por número. Verifique el estado, la cantidad original y el monto restante. Abra [compras](trades.md) y localice las ejecuciones correspondientes a la misma orden. Una orden completamente ejecutada y la orden cancelada desaparecerán ambos de la lista activa, pero cambiarán de posición de forma diferente.

Para la cancelación masiva, prefija el instrumento y el portafolio. Una vez recibido la respuesta, verifica cada una de las líneas originales, incluyendo órdenes que hayan sido parcialmente ejecutadas.

## Contenido recomendado

[Operaciones](../../../designer/user_interface/components/trades.md)
