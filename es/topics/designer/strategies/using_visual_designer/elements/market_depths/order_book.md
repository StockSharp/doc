# Libro de órdenes

![Designer Libro de órdenes 00](../../../../../../images/designer-order-book-00.png)

El cubo se usa para obtener el libro de órdenes del instrumento especificado.

### Conectores de entrada

- **Instrumento** - instrumento para el que necesita obtener un libro de órdenes.

### Conectores de salida

- **Libro de órdenes** - cambios del libro de órdenes desde el momento en que se suscribe a la recepción de datos (entrada del instrumento en la entrada del elemento).

## De fuente a tabla

Compruebe que el almacenamiento contenga instantáneas del libro de órdenes. Conecte la salida al input del [Panel de Libro de Órdenes](order_book_panel.md) y agregue el componente **Libro de órdenes** antes de iniciar. Seleccione el panel creado como fuente. En el punto de interrupción, antes de que se transfiera la segunda instantánea, la tabla puede seguir mostrando la primera. Compare los datos por tiempo.

![Fuente del libro de órdenes conectada al instrumento](../../../../../../images/designer-depth-view.png)

## Contenido recomendado

[Libro de órdenes agrupado](grouped_order_book.md)
