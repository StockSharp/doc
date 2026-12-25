# Estrategia de volumen máximo

Envíe [Ticks](../strategies/using_visual_designer/elements/data_sources/ticks.md) a su propio elemento. Almacene el inicio del minuto, el volumen máximo y el precio de la operación. La condición `tick.Volume <= _maximum` permite omitir valores menores o iguales al máximo. Para verificarlo, reemplácelo temporalmente por `tick.Volume < _maximum`. Debería aparecer un punto de interrupción adicional en el depurador cuando los volúmenes sean iguales. No se requieren órdenes de comercio para la experiencia.

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
