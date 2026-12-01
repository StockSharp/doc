# Modelo de eventos

El enfoque de construcción de esquemas en [Designer](../../../designer.md) se basa en la generación y el posterior procesamiento de eventos. Al construir una estrategia, no se sabe cuándo ocurrirá un evento de cambio de datos de mercado, pero puede suscribirse a este evento y procesarlo correspondientemente.

Cada cubo de [Designer](../../../designer.md) que tiene un parámetro de salida es el generador del evento. Y los cubos que tienen un parámetro de entrada pueden suscribirse al evento generado por el parámetro saliente. Suscribirse a un evento no es más que crear una línea de conexión entre dos cubos.

En el ejemplo, el cubo [Libro de órdenes](elements/market_depths/order_book.md) envía cada actualización al [Convertidor](elements/converters/converter.md) conectado. El convertidor lee `Bids[4].Price` y transmite a los cubos enlazados el precio del quinto nivel de compra.

![Designer modelo de eventos 00](../../../../images/designer_event_model_00.png)

## Contenido recomendado

[Primera estrategia](first_strategy.md)
