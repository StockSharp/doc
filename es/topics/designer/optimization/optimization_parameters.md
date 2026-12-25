# Parámetros de optimización

La optimización se realiza sobre parámetros de estrategia que tienen los siguientes tipos:

- Numéricos (enteros y fraccionarios)
- instrumento y tipo de datos de la lista seleccionada
- Tiempo ([TimeSpan](xref:System.TimeSpan))
- Valor booleano (Verdadero-Falso)
- Valor [Unit](../../api/strategies/unit_type.md)

De forma predeterminada, todos los parámetros con estos tipos aparecen en la [tabla de parámetros del optimizador](brute_force.md). Para excluir un parámetro de la optimización:

- En caso de [diagrama](../strategies/using_visual_designer.md), seleccione el bloque requerido, abra sus propiedades, cambie a **Configuraciones avanzadas** y desmarque la opción **Parámetros**:

![Designer Optimización 01](../../../images/designer-optimization-01.png)

- En el caso de [código](../strategies/using_code.md), debe escribir código al definir un parámetro y cambiar la propiedad [CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize):

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// desactivar el parámetro para optimización
_long.CanOptimize = false;
```

Después de cambiar los parámetros de optimización disponibles, vuelva a abrir el [panel de optimización](brute_force.md).

## Definir los valores a probar

Habilite solo las líneas necesarias. Para el período, establezca **De**, **Hasta**, y **Paso**. Para el instrumento o tipo de datos, elija valores de la lista. Si las fronteras numéricas son idénticas, el parámetro permanece fijo y debe incluirse en cada ejecución.

Para el rango desde 20 hasta 30 con un paso de 4, los valores obtenidos son 20, 24 y 28. El valor 30 se incluye automáticamente. Corrija la línea antes de la ejecución cuando el paso es cero. Verifique el número de opciones en cada línea contra [el número total de ensayos históricos](brute_force.md).

![Intervalos de periodos y paso de las dos medias móviles](../../../images/designer-parameter-range.png)
