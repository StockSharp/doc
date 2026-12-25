# Comprar/Vender

El componente **Comprar/Vender** es un grupo de tickets. Cada ticket muestra los mejores precios de un instrumento y registra órdenes sobre él en la cartera seleccionada. Un ticket se añade con el botón ![Designer botón Añadir 00](../../../../images/designer-creation-tool-00.png); en la primera conexión, el panel crea por sí solo tickets para los primeros instrumentos del mercado.

![Terminal Compra Venta 00](../../../../images/terminal-buy-sell-00.png)

## Configuración del ticket

El botón con el engranaje situado debajo del ticket abre su configuración: **Instrumento**, **Cartera**, **Volumen de trabajo**, **Profundidad** del libro de órdenes y qué bloques muestra el ticket:

- **Órdenes limitadas**: los botones **Comprar** y **Vender** con un campo de precio entre ellos; los botones junto al campo ponen en él el mejor precio de compra o de venta;
- **Órdenes de mercado**: **Comprar**, **Vender**, **Cerrar posición** e **Invertir posición** a mercado;
- **Cancelar todo**: un botón que cancela todas las órdenes del instrumento del ticket.

![Terminal Compra Venta 01](../../../../images/terminal-buy-sell-01.png)

El instrumento del ticket se puede cambiar arrastrando al ticket una fila de [Instrumentos](instruments.md); si se arrastra una fila de [Posiciones](positions.md), el ticket toma su instrumento y su cartera.

## Teclas de acceso rápido

El ticket del panel **Comprar/Vender** del [área de trabajo](../workspace.md) abierta en ese momento responde a las teclas: **F9**, comprar a mercado; **F10**, vender a mercado; **Esc**, cancelar todas las órdenes. Mientras el cursor está en un campo de entrada, las teclas no funcionan.

> [!WARNING]
> **F9** y **F10** envían al mercado órdenes de mercado reales sin confirmación.

## Dos tickets y enfoque de entrada

Pulse **+** para abrir otro instrumento. Cada ticket tiene su propio instrumento, cartera y cantidad. Después de editar el precio, compruebe dónde está el cursor. Dentro del campo, **Esc** termina la edición. Fuera de él, la misma tecla puede cancelar órdenes. Pruebe los atajos solo en un perfil de demostración.

## Cerrar o revertir una posición

En la demo, tras comprar 0,0045 y vender 0,0015 queda una posición larga de 0,003. El campo de cantidad aún indica 0,0015. En modo unidireccional, el botón verde de invertir genera una orden de venta de 0,006. Si se ejecuta por completo, la posición pasa a −0,003. El botón rojo de cerrar genera una orden de compra de 0,003.

El equipo calcula el volumen por posición. Espere una respuesta a la primera orden y verifique [ejecuciones](trades.md) y [posición](positions.md) hasta el siguiente clic.

## Contenido recomendado

[Libro de órdenes](order_book.md)

[Level 2](level_2.md)

[Menú principal](../ribbon.md)
