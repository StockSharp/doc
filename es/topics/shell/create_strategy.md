# Crear estrategia

## Escribir una estrategia en Shell

Esta sección se aplica a las versiones con editor integrado. Si en **Plantillas** solo aparecen SMA, SMA Index y dos estrategias Stairs, [añada una clase al código fuente](#shell-strategy-source). En esa versión, **Crear** añade la descripción de una plantilla.

Abra **Emulación**, pulse **+** y elija una plantilla de C#, F# o Python. Abra **Código** en la configuración de la estrategia. Modifique la plantilla y seleccione un instrumento con datos históricos para probar su idea.

![Código de la estrategia en la pestaña de código del simulador](../../images/shell-code-editor.png)

Para la primera comprobación, seleccione **C#**, establezca el instrumento y la historia, abra **Código** y presione **F5**. Si en lugar de detenerse aparece un mensaje del compilador, localice el número de línea y la posición en los paréntesis. Por ejemplo, si el compilador espera un punto y coma, revise el final de la expresión anterior. Corrija el texto y reinicie. Para asegurar que la estrategia reciba velas, establezca un punto de interrupción en el manejador.

### Comprobar una condición en cada vela

1. Busque `OnCandle` en la plantilla de C#. Sitúe el cursor en la línea de `LogInfo` y pulse **F9**. En ese punto tanto `close` como `size` ya tienen un valor.
2. Pulse dentro del editor y luego **F5**. Cuando la ejecución se detenga, examine las variables locales. Despliegue `candle` para ver sus campos. La línea amarilla indica la siguiente instrucción.

![Variables locales antes de registrar la vela](../../images/shell-debug-locals-00.png)

Seleccione `close` y pulse **Ctrl+Alt+Q**. Añada dos expresiones más al panel de inspección y confirme cada una con **Enter**.

- `close > candle.OpenPrice` indica si la vela cerró por encima de la apertura.
- `close * size` multiplica el precio de cierre por el volumen de la orden.

Vuelva a pulsar **F5**. En la siguiente pausa el depurador evalúa las expresiones y resalta los cambios. En el ejemplo el cierre pasó de 61.287,40 a 61.792,20.

![Cambio del precio y de las expresiones en la vela siguiente](../../images/shell-debug-watch-00.png)

Para editar una expresión, seleccione la fila en el panel de inspección y pulse **F2**. Por ejemplo, cambie `candle` por `candle.ClosePrice` y pulse **Enter**. Use **→** y **←** para desplegar y contraer los campos de un objeto o elementos de una colección.

Para detenerse solo en velas alcistas, pulse **Shift+F9** en el punto de interrupción e introduzca `close > candle.OpenPrice`. Continúe con **F5**. Sitúe el punto después de la asignación a `close` para poder leer la variable.

![Condición del punto de interrupción y dos expresiones en seguimiento](../../images/shell-editor-condition.png)

En el ejemplo BTCUSDT con velas de quince minutos para el 1 de marzo de 2024, establezca la condición después de la segunda pausa. La vela de 00:15 UTC cerró a 61 792,20. Las tres velas siguientes cerraron por debajo de sus precios de apertura. Presione **F5** para saltarlas y deténgase en la vela de 01:15 UTC, que cerró a 61 580,00. Si el depurador se detiene cada vez, revise la expresión y haga clic en **Aplicar**.

**F10** ejecuta una llamada completa, **F11** entra en ella y **Shift+F11** vuelve al código que la invocó. **Shift+F5** termina la depuración. Compare los [resultados de la emulación](user_interface/emulation.md) con las ejecuciones.

[Comprobar una señal de medias móviles en Designer](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## Añadir una estrategia al código fuente de Shell

Las estrategias incluidas en [Shell](../shell.md) están en `Shell.Avalonia/Shell.Core/Strategies/`. Una propia se añade en el mismo sitio y pasa por tres pasos: la clase de la estrategia, la entrada en el catálogo y, si hace falta, un panel propio.

## Clase de la estrategia

Una estrategia es un descendiente normal de `Strategy` de StockSharp. No tiene nada específico de Shell:

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "Mi estrategia";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// El grupo se toma de los recursos para que el parámetro quede en el mismo grupo que los estándar.
			.SetDisplay("Longitud", "Longitud de la media móvil", LocalizedStrings.Parameters)
			.SetOptimize(10, 50, 5);
	}

	public int Length
	{
		get => _length.Value;
		set => _length.Value = value;
	}

	protected override void OnStarted2(DateTime time)
	{
		base.OnStarted2(time);

		// suscripciones a datos y lógica de negociación
	}
}
```

El punto de entrada es `OnStarted2(DateTime)`, no `OnStarted`: cuando se llama, la estrategia ya ha recibido el instrumento, la cartera y la conexión, por lo que puede suscribirse a los datos aquí mismo.

Un parámetro declarado con `Param(...)` y con `SetOptimize(...)` definido aparece automáticamente en la pestaña [Optimización](user_interface/optimization.md): la lista de parámetros que se iteran y los límites de la iteración se leen de la propia estrategia, no se definen por separado.

## Catálogo de estrategias

Para que la estrategia aparezca en la ventana de selección, hay que añadirla en dos sitios.

El primero es la fábrica de `BuiltInStrategies`, que crea una instancia por el identificador de tipo:

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

Agrega una descripción a la lista `_all` de la clase `BuiltInStrategyTemplates`. Declara la constante `MyTypeId` allí también y referencia a ella en la fábrica como `BuiltInStrategyTemplates.MyTypeId`.

```cs
new StrategyTemplateDefinition(MyTypeId, "Mi estrategia", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "Longitud", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` devuelve el instrumento, el portafolio, el volumen y la serie de velas. Para cada parámetro adicional, especifique la clave, la etiqueta, el tipo, el valor inicial, la bandera de obligatoriedad, el mínimo y el máximo.

Para fines generales, `StrategyTemplateKinds.Generic` es adecuado. Las estrategias integradas tienen los valores `Sma`, `SmaIndex`, `StairsTrend`, `StairsCountertrend`. Los diagramas importados desde el Diseñador tienen la forma `Designer`.

Los valores que el usuario establece en la pestaña **Parámetros** se aplican a la instancia en `StrategyMaterializer`: allí también se añade una nueva interpretación de parámetros.

Shell guarda y restaura la configuración de la estrategia: no hace falta escribir código de guardado aparte.

### Probar un rompimiento de rango

En el ejemplo `RangeBreakoutStrategy`, en una vela cerrada, el precio de cierre se compara con los límites de la **anterior** vela. Primero, guarde los límites anteriores en variables locales. Luego, actualice los campos máximo y mínimo con los valores de la vela actual. La primera observación solo establece los límites.

En el catálogo de plantillas, el ejemplo tiene identificador `RangeBreakout` y nombre **Range Breakout**. En `StrategyMaterializer.ApplyBuiltInParameters`, asigne al propiedad `Series` el valor `GetSeries(draft)`. De lo contrario, cambiar otra serie en la interfaz podría no afectar la suscripción de la estrategia.

![Range Breakout en las plantillas de estrategias](../../images/shell-breakout-00.png)

Después de reconstruir, seleccione la nueva fila en **Emulación**. La prueba de marzo de 2024 sobre velas de quince minutos `BTCUSDT@BNBFT` produjo 564 operaciones. Para verificar el resultado, compara las horas, precios y cantidades de la primera compra y la siguiente venta.

## Panel propio

Si basta con el panel estándar de parámetros, no hay que hacer nada: Shell lo muestra por sí solo. Un panel propio hace falta cuando la estrategia tiene algo que mostrar además de los parámetros: cómo configurarlo y cómo observarla se describe en la sección [Crear panel de estrategia](create_strategy_panel.md).

## Contenido recomendado

[Crear panel de estrategia](create_strategy_panel.md)

[Ejecutar estrategias desde Designer](run_strategies_from_designer.md)
