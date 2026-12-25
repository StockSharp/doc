# Índice

![Designer Índice 00](../../../../../../images/designer-index-00.png)

El cubo se usa para crear su propio índice.

### Conectores de salida

- **Instrumento** - índice calculado, representado como **Instrumento**.

### Parámetros

- **Índice** - fórmula matemática de una combinación de varios instrumentos (por ejemplo, (AAPL@NASDAQ+10)\*(abs(20\/GOOG@NYSE)).
- **Ignorar errores** - la bandera establecida indica que los errores se ignorarán al calcular el índice.
- **Calcular información ampliada** - la bandera establecida indica que, al calcular el índice, además de la información básica (volumen total, precio de apertura, precio de cierre, precio máximo, precio mínimo), se calculará la información extendida (volumen total negociado, volumen de apertura, volumen de cierre, volumen máximo, volumen mínimo).

Las fórmulas matemáticas disponibles son similares a las del cubo [Fórmula](../common/formula.md).

## Dos precios y un índice

Para `SBER@MICEX` y `GAZP@TQBR`, tome velas de cinco minutos durante el mismo periodo de tiempo. Reste dos veces el precio de cierre de GAZP al precio de cierre de SBER. Verifique manualmente los primeros dos puntos. El cálculo del índice no envía órdenes.

Para [verificar dos posiciones](../../../../videos/pair_trading.md) en el simulador, use cotizaciones sincronizadas. Si una fuente actualiza más tarde, verifique si ambos precios caen dentro del mismo [intervalo de sincronización](../common/sync.md).

![Dos fuentes sincronizadas y ramas de la estrategia de pares](../../../../../../images/designer-pair-index.png)

## Contenido recomendado

[Variable](variable.md)
