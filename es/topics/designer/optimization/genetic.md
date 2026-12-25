# Genética

**Designer** admite la optimización tanto por el [método de fuerza bruta](brute_force.md) como basada en algoritmos genéticos. La optimización genética acelera significativamente el proceso de búsqueda de parámetros óptimos.

Para habilitar la optimización **Genético**, debe:

- cambiar el modo:

  ![Genética 00](../../../images/designer-optimization-genetic-00.png)

- establecer los parámetros de optimización:

  ![Genética 01](../../../images/designer-optimization-genetic-01.png)

- como función objetivo (Fitness), puede especificar una fórmula extendida:

  ![Genética 02](../../../images/designer-optimization-genetic-02.png)

  Por ejemplo, realizar cálculos no solo por **Beneficio**, sino también en relación con su **Drawdown máximo**. Las funciones matemáticas disponibles son similares a las del bloque [Fórmula](../strategies/using_visual_designer/elements/common/formula.md).

> [!TIP]
> La optimización mediante genética no es determinista. Por lo tanto, determinar el número exacto de iteraciones y, en consecuencia, el tiempo total necesario, es imposible, a diferencia de la [búsqueda por fuerza bruta](brute_force.md).

## Comparación con búsqueda exhaustiva

Para los mismos nueve pares, asigne una calificación como ganancia neta después de restar la caída máxima absoluta. Para los pares 10 y 30, un resultado de 0,16 con una caída de 0,25 produce una calificación de −0,09. Al comparar dos ensayos históricos, evalúe ambas coordenadas del par.

La búsqueda evalúa parte de las combinaciones. Ninguna de las dos pruebas incluyó el par 15 y 30, aunque obtuvo el mayor beneficio neto en la [búsqueda exhaustiva](brute_force.md). En una cuadrícula pequeña conviene probar todas las combinaciones. Reserve otro período para validar los resultados en fechas distintas.

![Ajustes de búsqueda genética y fórmula de aptitud](../../../images/designer-genetic-score.png)
