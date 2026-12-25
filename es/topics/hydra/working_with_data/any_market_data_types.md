# Cualquier tipo de dato de mercado

[Hydra](../../hydra.md) permite usar tipos de datos alternativos para obtener distintos tipos de datos de mercado.

Esto es necesario si la fuente no permite descargar los datos de mercado requeridos. Así, por ejemplo, se pueden usar varios tipos de datos de mercado a la vez para construir el **libro de órdenes**.

¡IMPORTANTE\! **Libro de órdenes** puede construirse a partir de **Registro de órdenes** o **Level 1**, siempre que estos tipos de datos contengan los mejores precios.

A partir de **Level 1** se obtiene un libro de órdenes solo con los mejores precios: una fila para la compra y otra para la venta. El libro de órdenes con toda la profundidad seleccionada se construye a partir del **Registro de órdenes**, que contiene cada orden registrada, cancelada y ejecutada.

Recuerde que los valores de **Level 1** se pueden descargar desde cualquier fuente que proporcione datos de mercado en tiempo real. **Level 1** también se puede recibir mediante [conversión](../tasks/converter.md) desde **libro de órdenes**.

Para construirlo, debe:

1. Seleccionar el período y el instrumento para los que desea obtener datos de mercado.![Hydra construir el libro de órdenes a partir del registro de órdenes](../../../images/hydra-level-1-build-depth-data.png)
2. Seleccionar el campo **Construir a partir de** y elegir el tipo de datos requerido.![Hydra tipo de construcción de datos](../../../images/hydra-type-build-data.png)

   ¡IMPORTANTE\! Si se seleccionan **Libro de órdenes, Registro de órdenes, Level 1** como fuente para construir una vela, aparece una selección de parámetros adicionales.![Hydra propiedades extendidas de construcción de datos](../../../images/hydra-ext-proper-build-data.png)
3. Después de establecer los parámetros, haga clic en el botón ![Hydra velas](../../../images/hydra-candles.png).![Hydra resultado de construir el libro de órdenes a partir del registro de órdenes](../../../images/hydra-level-1-build-depth-data-result.png)

Para construir **Velas**, también está disponible la opción de construir velas de un marco temporal mayor a partir de velas de un marco temporal menor.

Por ejemplo, si hay velas con un marco temporal de 1 minuto, puede construir velas con un marco temporal de 5 minutos a partir de ellas seleccionando el tipo correspondiente en la línea **Construir a partir de**.

**Ver [tutorial en video](../videos/building_order_books.md)**

## ¿Por qué la profundidad del libro de órdenes difiere?

Compare un momento para tres opciones de **Construir desde**. Los niveles guardados se muestran en las capturas de pantalla. Cuando se construye solo a partir de los mejores precios, el Nivel 1 muestra la mejor oferta y la mejor demanda. Cuando se construye a partir del registro de órdenes, el resultado depende de la secuencia de registros de órdenes, ejecuciones y cancelaciones.

Después de cambiar la fuente, presione **Buscar** nuevamente. Compare la oferta mejorada antes y después de la ejecución de la orden. Si no hay volumen en este nivel, el mejor precio debería ser el precio siguiente disponible. Para verificación, guarde el tiempo de la instantánea y el método de construcción.
