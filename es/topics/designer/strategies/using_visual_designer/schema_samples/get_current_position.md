# Obtener posición actual

Este esquema calcula el volumen de la orden para invertir una posición.

![Designer Determinación de la posición de volumen 00](../../../../../images/designer_determination_of_volume_position_00.png)

El cubo [Posición](../elements/positions/current.md) lee la posición del instrumento y la cartera seleccionados en la estrategia si ambas entradas quedan sin conectar. Conecte su salida a la entrada `pos` de los dos cubos **Fórmula**.

Use `pos + 1` con la **Validación** `pos == 0`. Esta rama devuelve un volumen inicial de 1 si la posición es cero. Use `abs(pos) * 2` con la **Validación** `pos != 0` para obtener el volumen necesario para invertir una posición abierta.

Conecte ambas salidas a **Combinación** con el tipo **Valor numérico**. Solo la rama que cumple su validación emite un valor.

## Contenido recomendado

[Obtener nivel de precio del libro de órdenes](get_order_book_price_level.md)
