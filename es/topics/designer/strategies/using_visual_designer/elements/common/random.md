# Valor aleatorio

![Designer aleatorio 00](../../../../../../images/designer-random-00.png)

Este bloque se usa para generar un valor aleatorio.

## Conectores de entrada

- **Activador** - señal (cualquier valor excepto `False`) que determina el momento en que debe pasarse un valor aleatorio generado por el conector de salida.

## Conectores de salida

- **Valor** - valor aleatorio.

## Parámetros

- **Mín** - límite mínimo permisible del valor.
- **Máx** - límite máximo permisible del valor.

![Designer aleatorio 01](../../../../../../images/designer-random-01.png)

## Pruebe ambas ramas con entradas determinísticas

Conecte la salida con la comparación `> 2`. Establezca ambos límites en 2. Verifique el resultado falso. Luego establezca el rango desde 3 hasta 4 para verificar la rama verdadera. Solo después de eso amplíe el rango en ambos lados del umbral. Los resultados de las ejecuciones individuales pueden variar. Para la verificación de rentabilidad, utilice datos de entrada reproducibles.

![Límites del generador de números aleatorios](../../../../../../images/designer-random-bounds.png)

## Véase también

[Cambio en P/L](pnl_strategy.md)
