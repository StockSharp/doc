# Retraso de valor

![Designer retraso 00](../../../../../../images/designer-delay-00.png)

Este componente se usa para retrasar la transmisión de un valor durante un número especificado de iteraciones.

## Conectores de entrada

- **Activador** – señal (cualquier valor excepto `False`) que inicializa el contador interno para iniciar la cuenta atrás del retraso.
- **Entrada** - cualquier valor entrante (excepto [velas no finalizadas](../data_sources/candles.md) o [valores de indicador no finales](indicator.md)) que disminuye el contador interno. Cuando el contador llega a cero, se desactiva y el conector de salida se activa. Si el contador no fue activado por **Activador**, los valores entrantes se ignoran.

## Conectores de salida

- **Señal** – emite una señal cuando el contador llega a cero, indicando el final del retraso.

## Parámetros

- **Duración** - especifica la duración del retraso en iteraciones.

![Designer retraso 01](../../../../../../images/designer-delay-01.png)

## ¿Cómo contar eventos?

En el panel, encuentre **Retraso de señal**. Establezca el disparador en verdadero, y conecte la entrada a velas completadas. Para un retraso de 2, verifique la segunda vela. Para un retraso de 3, verifique la tercera vela. Una vez activado el disparador, un disparador persistente en verdadero puede iniciar un nuevo conteo. En el ejemplo con un retraso de 2, la próxima parada ocurre en la cuarta vela. Cuando el disparador es falso, los datos pasan, pero el conteo no comienza.

## Véase también

- [Comparación](comparison.md)
