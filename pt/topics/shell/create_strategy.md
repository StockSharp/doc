# Criar estratégia

## Escrever uma estratégia no Shell

Esta seção se aplica às versões com editor integrado. Se a janela **Modelos** listar apenas SMA, SMA Index e duas estratégias Stairs, [adicione uma classe ao código-fonte](#shell-strategy-source). Nessa versão, **Criar** adiciona a descrição de um modelo.

Abra **Emulação**, clique em **+** e escolha um modelo de C#, F# ou Python. Abra **Código** nas configurações da estratégia. Altere o modelo e selecione um instrumento com dados históricos para testar sua ideia.

![Código da estratégia na aba de código do simulador](../../images/shell-code-editor.png)

Para a primeira verificação, selecione **C#**, defina o instrumento e a história, abra **Código** e pressione **F5**. Se, em vez de parar, aparecer uma mensagem de compilação, localize o número da linha e a posição nos parênteses. Por exemplo, se o compilador espera um ponto-e-vírgula, verifique o final da expressão anterior. Corrija o texto e reinicie. Para garantir que a estratégia receba velas, defina um ponto de interrupção no manipulador.

### Verificar uma condição a cada vela

1. Procure `OnCandle` no modelo de C#. Posicione o cursor na linha de `LogInfo` e pressione **F9**. Nesse ponto, `close` e `size` já têm valores.
2. Clique no editor e pressione **F5**. Na primeira pausa, examine as variáveis locais. Expanda `candle` para ver os campos da vela. A linha amarela indica a próxima instrução.

![Variáveis locais antes do registro da vela](../../images/shell-debug-locals-00.png)

Selecione `close` e pressione **Ctrl+Alt+Q**. Adicione mais duas expressões ao painel de inspeção e confirme cada uma com **Enter**.

- `close > candle.OpenPrice` indica se a vela fechou acima do preço de abertura.
- `close * size` multiplica o preço de fechamento pelo volume da ordem.

Pressione **F5** novamente. Na próxima pausa, o depurador recalcula as expressões e destaca as alterações. No exemplo, o fechamento passou de 61.287,40 para 61.792,20.

![Preço e valores das expressões na vela seguinte](../../images/shell-debug-watch-00.png)

Para editar uma expressão, selecione a linha no painel de inspeção e pressione **F2**. Por exemplo, troque `candle` por `candle.ClosePrice` e pressione **Enter**. Use **→** e **←** para expandir e recolher os campos de um objeto ou os itens de uma coleção.

Para parar apenas nas velas de alta, pressione **Shift+F9** no ponto de interrupção e digite `close > candle.OpenPrice`. Continue com **F5**. Coloque o ponto após a atribuição a `close` para que a variável esteja disponível.

![Condição do ponto de interrupção e duas expressões monitoradas](../../images/shell-editor-condition.png)

No exemplo com velas de quinze minutos de BTCUSDT de 1 de março de 2024, defina a condição após a segunda pausa. A vela das 00:15 UTC fechou em 61 792,20. As três velas seguintes fecharam abaixo da abertura. Pressione **F5** para que o depurador pule essas velas e pare na das 01:15 UTC, com fechamento de 61 580,00. Se ele parar a cada vela, confira a expressão e clique em **Aplicar**.

**F10** executa a chamada inteira, **F11** entra nela e **Shift+F11** volta ao código que fez a chamada. **Shift+F5** encerra a depuração. Compare os [resultados da emulação](user_interface/emulation.md) com as execuções.

[Verificar um sinal de médias móveis no Designer](../designer/strategies/using_code/editor.md)

<a id="shell-strategy-source"></a>

## Adicionar uma estratégia ao código-fonte do Shell

As estratégias incluídas no [Shell](../shell.md) estão em `Shell.Avalonia/Shell.Core/Strategies/`. Uma própria adiciona-se no mesmo sítio e passa por três passos: a classe da estratégia, a entrada no catálogo e, se for preciso, um painel próprio.

## Classe da estratégia

Uma estratégia é um descendente normal de `Strategy` da StockSharp. Não tem nada específico do Shell:

```cs
public class MyStrategy : Strategy
{
	private readonly StrategyParam<int> _length;

	public MyStrategy()
	{
		Name = "A minha estratégia";

		_length = Param(nameof(Length), 20)
			.SetGreaterThanZero()
			// O grupo é obtido dos recursos para que o parâmetro fique no mesmo grupo que os padrão.
			.SetDisplay("Comprimento", "Comprimento da média móvel", LocalizedStrings.Parameters)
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

		// subscrições de dados e lógica de negociação
	}
}
```

O ponto de entrada é `OnStarted2(DateTime)`, e não `OnStarted`: quando é chamado, a estratégia já recebeu o instrumento, a carteira e a ligação, pelo que pode subscrever os dados aqui mesmo.

Um parâmetro declarado com `Param(...)` e com `SetOptimize(...)` definido aparece automaticamente no separador [Otimização](user_interface/optimization.md): a lista de parâmetros iterados e os limites da iteração são lidos da própria estratégia, e não definidos à parte.

## Catálogo de estratégias

Para que a estratégia apareça na janela de seleção, é preciso adicioná-la em dois sítios.

O primeiro é a fábrica de `BuiltInStrategies`, que cria uma instância pelo identificador de tipo:

```cs
public static Strategy TryCreate(string templateTypeId)
{
	...
	if (templateTypeId.Equals(MyTypeId, StringComparison.OrdinalIgnoreCase))
		return new MyStrategy();
	...
}
```

Adicione uma descrição à lista `_all` da classe `BuiltInStrategyTemplates`. Declare a constante `MyTypeId` lá também e faça referência a ela na fábrica como `BuiltInStrategyTemplates.MyTypeId`.

```cs
new StrategyTemplateDefinition(MyTypeId, "Minha estratégia", StrategyTemplateKinds.Generic, true,
[
	.. CommonParameters(),
	new("Length", "Comprimento", StrategyParameterKinds.Integer, "20", true, 1, null),
])
```

`CommonParameters()` retorna o instrumento, o portfólio, o volume e a série de velas. Para cada parâmetro adicional, especifique a chave, a etiqueta, o tipo, o valor inicial, a bandeira de obrigatoriedade, o mínimo e o máximo.

Para fins gerais, `StrategyTemplateKinds.Generic` é apropriado. As estratégias integradas têm os valores `Sma`, `SmaIndex`, `StairsTrend`, `StairsCountertrend`. Diagramas importados do Designer têm a forma `Designer`.

Os valores definidos pelo usuário na aba **Parâmetros** são aplicados à instância no `StrategyMaterializer`: lá, é adicionado também um novo parsing de parâmetros.

O Shell guarda e restaura as definições da estratégia: não é preciso escrever código de gravação à parte.

### Testar uma quebra de faixa

No exemplo `RangeBreakoutStrategy`, em uma vela fechada, o preço de fechamento é comparado com as bordas da **anterior** vela. Primeiro, salve as bordas anteriores em variáveis locais. Em seguida, atualize os campos máximo e mínimo com os valores da vela atual. A primeira observação estabelece apenas as bordas.

No catálogo de modelos, o exemplo possui identificador `RangeBreakout` e nome **Range Breakout**. Em `StrategyMaterializer.ApplyBuiltInParameters`, atribua ao propriedade `Series` o valor `GetSeries(draft)`. Caso contrário, alterações em outra série na interface podem não afetar a assinatura da estratégia.

![Range Breakout nos modelos de estratégias](../../images/shell-breakout-00.png)

Após a compilação, escolha a nova linha em **Emulação**. O teste com velas de quinze minutos de `BTCUSDT@BNBFT` em março de 2024 produziu 564 negócios. Para conferir, compare o horário, o preço e a quantidade da primeira compra e da venda seguinte.

## Painel próprio

Se o painel padrão de parâmetros for suficiente, não é preciso fazer nada: o Shell mostra-o por si só. Um painel próprio é necessário quando a estratégia tem algo a mostrar além dos parâmetros: como o configurar e como observar a estratégia está descrito na secção [Criar painel de estratégia](create_strategy_panel.md).

## Conteúdo recomendado

[Criar painel de estratégia](create_strategy_panel.md)

[Executar estratégias a partir do Designer](run_strategies_from_designer.md)
