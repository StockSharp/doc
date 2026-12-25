# Velas

![Designer velas 00](../../../../../../images/designer-candles-00.png)

Este bloque se usa para construir velas para un instrumento especificado.

### Conectores de entrada

- **Instrumento** – instrumento para el que deben construirse las velas con los parámetros dados.

### Conectores de salida

- **Velas** – velas construidas.

### Parámetros

- **Serie** – tipo de serie de velas y parámetros para el tipo especificado;
- **Solo formadas** – pasar a la salida solo velas completamente formadas o cualquier cambio;
- **Marco temporal menor** – construir velas a partir de un marco temporal menor;
- **Suscribirse por señal** – suscribirse a datos solo después de recibir un disparador.

## ¿Por qué podría faltar la última vela?

En un historial corto, desmarque la bandera **Solo formados** y vuelva a ejecutar la prueba. Compare la hora de apertura y el volumen de la última vela con el resultado cuando está habilitada la bandera. La vela activa puede cambiar varias veces durante la finalización del intervalo. Una nueva actualización de la misma vela no puede considerarse otra vela final. Vea [Construcción de velas a partir de ticks](../../../../videos/candles_build_ticks.md).

## Véase también

[Level 1](level_1.md)
