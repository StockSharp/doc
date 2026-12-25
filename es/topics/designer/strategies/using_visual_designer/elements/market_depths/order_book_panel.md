# Panel de libro de órdenes

![Designer Panel del libro de órdenes](../../../../../../images/designer-order-book-panel.png)

El cubo está diseñado para mostrar el libro de órdenes en un componente gráfico especializado [Libro de órdenes](../../../../user_interface/components/order_book.md).

El componente [Libro de órdenes](../../../../user_interface/components/order_book.md) debe añadirse desde el grupo [Componentes](../../../../user_interface/components.md) de las pestañas **Backtest** o **Operaciones**. Más detalles sobre el componente [Libro de órdenes](../../../../user_interface/components/order_book.md) se encuentran en la sección [Libro de órdenes](../../../../user_interface/components/order_book.md).

### Conectores de entrada

- **Libro de órdenes** - libro de órdenes que debe mostrarse.
- **Orden** - orden cuyo volumen debe mostrarse en la columna *Volumen propio*.
- **Error de orden** - error de registro o cancelación de una orden, para el que debe mostrarse animación.

## ¿Por qué está vacío la tabla?

Revise secuencialmente el [libro de órdenes](order_book.md), la conexión al panel y la fuente seleccionada del componente gráfico. Si se han abierto múltiples estrategias, asegúrese de que la tabla pertenezca al documento correcto. Una vez finalizado el test, cambie a la pestaña adjunta y vuelva. El último instantánea obtenido debería permanecer visible.

## Véase también

[Libro de órdenes agrupado](grouped_order_book.md)
