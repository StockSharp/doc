# Criar painel de estratégia

Cada estratégia do [Shell](../shell.md) tem dois painéis: o painel de configuração na área [Emulação](user_interface/emulation.md) e o painel de acompanhamento na área [Tempo real](user_interface/real_time.md). Por predefinição, ambos são comuns: a tabela de parâmetros e, para a emulação, um separador com as definições do histórico. Um painel próprio é necessário quando a estratégia tem algo mais a mostrar.

## Modelo

Os painéis estão em `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`. Um próprio é um `UserControl` normal do Avalonia, dentro do qual se usa um dos dois painéis comuns:

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="A minha estratégia, teste" />
</UserControl>
```

`TestingView` é o painel de configuração e `MonitoringView`, o painel de acompanhamento. A propriedade `Header` é o texto com que o painel se designa a si próprio na sua barra de título.

O contexto de dados do painel é sempre `StrategyDraftViewModel`, o mesmo modelo que o utilizador edita. Através dele estão disponíveis o nome da estratégia, os seus parâmetros, as definições da execução e o estado atual, pelo que os elementos próprios se ligam a ele diretamente, sem recorrer à janela principal.

## Associação do painel à estratégia

Que painel é mostrado para que estratégia decide-o `StrategyDraftViewLocator`. Aí são enumerados os pares «área \+ tipo de modelo \- painel»:

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// Trate aqui os demais tipos de modelo.
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

As duas últimas linhas são precisamente os painéis predefinidos: uma estratégia para a qual não foi adicionado nada recebe-os.

## Atualizar um contador automaticamente

Para a [estratégia de breakout](create_strategy.md), adicione uma opção separada antes do geral `Backtest`. Verifique duas propriedades do modelo para garantir que o painel seja usado exclusivamente para este modelo no emulação.

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

Na primeira linha da grade, anexe blocos de texto aos campos `Name` e `Performance.Trades`. Na segunda linha, coloque o `TestingView`. Após parar, compare o contador com a coluna **Número de negócios**. As atualizações durante o cálculo podem chegar em momentos diferentes. Clique na engrenagem ao lado do SMA regular. Não há uma linha adicional acima dos parâmetros. Volte para a estratégia e clique na engrenagem dela. O contador mostra novamente o resultado dessa instância.

![Resultados separados de Range Breakout e SMA](../../images/shell-breakout-repeat.png)

Para verificar via [DesktopDriver](../mcp/desktop_driver.md), atribua `AutomationProperties.AutomationId="LessonTrades"` a um bloco de texto. Encontre-o usando `ui_find`. Na resposta de `ui_snapshot`, leia `state.text.value`. Compare o valor com `TradesCount` na linha exigida de `ui_grid_rows` após o encerramento. Para uma instância recém-criada antes do início, o valor é zero.

## Exibir velas e uma média móvel

Uma classe de estratégia pode implementar `IShellStrategyChartSource`. O método `PrepareChart` recebe o gráfico do Shell. Adicione uma vela a uma área de vela via `AddCandles()` e uma média via `AddIndicator(average)`.

No manipulador de vela, forme os dados e envie-os para o gráfico em uma única chamada. Use o mesmo tempo para o ponto da vela e do indicador.

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

Na inicialização, redefina o estado do indicador. Em `ReleaseChart`, libere as referências aos elementos e ao gráfico. No exemplo, a média móvel é utilizada apenas para exibição. No exemplo, no histórico de março de BTCUSDT com intervalo de 15 minutos, o primeiro valor de SMA(20) é 61 310,105. Adicione os 20 preços de fechamento iniciais e divida por 20. O ponto corresponde à vela às 04:45 UTC em 1 de março. Seu valor é conhecido após o fechamento da vela.

Reinicie a **mesma instância**. Na legenda, deverá permanecer uma série de velas e uma linha. Ambos os cálculos produziram 2 879 velas, 2 860 valores médios e 564 execuções. A verificação da execução de operações confirmou que o tempo, a direção, o preço e o volume de cada operação estavam alinhados.

![Velas e linha laranja da SMA 20 no mesmo painel](../../images/shell-custom-chart-00.png)

## O que não é preciso mostrar

Não é preciso desenhar no próprio painel o gráfico de negócios, as estatísticas, a curva de rendibilidade, as ordens nem os negócios próprios: são painéis à parte ao lado, e enchem-se sozinhos para qualquer estratégia.

## Conteúdo recomendado

[Criar estratégia](create_strategy.md)
