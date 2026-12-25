# Crear panel de estrategia

Cada estrategia de [Shell](../shell.md) tiene dos paneles: el panel de configuración en el área [Emulación](user_interface/emulation.md) y el panel de supervisión en el área [Tiempo real](user_interface/real_time.md). De forma predeterminada, ambos son comunes: la tabla de parámetros y, para la emulación, una pestaña con la configuración del historial. Un panel propio hace falta cuando la estrategia tiene algo más que mostrar.

## Plantilla

Los paneles están en `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`. Uno propio es un `UserControl` normal de Avalonia, dentro del cual se usa uno de los dos paneles comunes:

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="Mi estrategia, prueba" />
</UserControl>
```

`TestingView` es el panel de configuración y `MonitoringView`, el panel de supervisión. La propiedad `Header` es el texto con el que el panel se nombra a sí mismo en su barra de título.

El contexto de datos del panel es siempre `StrategyDraftViewModel`, el mismo modelo que edita el usuario. A través de él están disponibles el nombre de la estrategia, sus parámetros, la configuración de la ejecución y el estado actual, por lo que los elementos propios se enlazan con él directamente, sin recurrir a la ventana principal.

## Vinculación del panel con la estrategia

Qué panel se muestra para qué estrategia lo decide `StrategyDraftViewLocator`. Allí se enumeran los pares «área \+ tipo de plantilla \- panel»:

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// Procese aquí los demás tipos de plantilla.
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

Las dos últimas líneas son precisamente los paneles predeterminados: una estrategia para la que no se ha añadido nada los recibe.

## Actualizar un contador automáticamente

Para la [estrategia de breakout](create_strategy.md), agregue una opción separada antes del general `Backtest`. Verifique dos propiedades del modelo para asegurarse de que el panel se utilice exclusivamente para este plantilla en simulación.

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

En la primera fila de la cuadrícula, vincule los bloques de texto a `Name` y `Performance.Trades`. Coloque `TestingView` en la segunda fila. Al detener la prueba, compare el contador con la columna **Número de operaciones**. Durante el cálculo, los valores pueden actualizarse en momentos distintos. Pulse el engranaje de la SMA estándar. No hay ninguna fila adicional encima de los parámetros. Vuelva a su estrategia y pulse su engranaje. El contador vuelve a mostrar el resultado de esa instancia.

![Resultados independientes de Range Breakout y SMA](../../images/shell-breakout-repeat.png)

Para verificar mediante [DesktopDriver](../mcp/desktop_driver.md), asigne `AutomationProperties.AutomationId="LessonTrades"` a un bloque de texto. Busquélo utilizando `ui_find`. En la respuesta de `ui_snapshot`, lea `state.text.value`. Compare el número con `TradesCount` en la fila requerida de `ui_grid_rows` tras detenerse. Para una instancia recién creada antes del inicio, el valor es cero.

## Mostrar velas y una media móvil

Una clase de estrategia puede implementar `IShellStrategyChartSource`. El método `PrepareChart` recibe el gráfico desde Shell. Añada una vela al área de una vela mediante `AddCandles()` y un promedio mediante `AddIndicator(average)`.

En el maneja de la vela, forme los datos y envíelos al gráfico en una sola llamada. Utilice el mismo tiempo para el punto de la vela y el indicador.

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

Al iniciar, reinicie el estado del indicador. En `ReleaseChart`, libere referencias a elementos y al gráfico. En el ejemplo, la media móvil se utiliza únicamente para visualización. En el ejemplo, en la historia de marzo de BTCUSDT con un intervalo de 15 minutos, el primer valor de SMA(20) es 61 310,105. Sume los primeros 20 precios de cierre y divídalo entre 20. El punto corresponde a la vela a las 04:45 UTC del 1 de marzo. Su valor se conoce tras el cierre de la vela.

Reinicie la **misma instancia**. En la leyenda, debería quedar una serie de velas y una línea. Ambos cálculos produjeron 2 879 velas, 2 860 valores promedio y 564 ejecuciones. La verificación de la ejecución de operaciones confirmó que el tiempo, la dirección, el precio y el volumen de cada operación coincidían.

![Velas y línea naranja de SMA 20 en el mismo panel](../../images/shell-custom-chart-00.png)

## Qué no hace falta mostrar

No hace falta dibujar en el propio panel el gráfico de operaciones, las estadísticas, la curva de rentabilidad, las órdenes ni las operaciones propias: son paneles aparte situados al lado, y se rellenan solos para cualquier estrategia.

## Contenido recomendado

[Crear estrategia](create_strategy.md)
