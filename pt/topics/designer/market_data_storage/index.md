# Índice

Abra **Dados de mercado** e crie um índice. Antes disso, salve as cartas para ambos os instrumentos. Por exemplo, defina o código `RATIO@BNB`, passo de preço 0,0001, e a expressão `BTCUSDT@BNB / ETHUSDT@BNB`. Verifique a fórmula, salve-a e, em seguida, reabra a carta.

Compare os preços de fechamento de duas velas do mesmo intervalo. Divida o primeiro pelo segundo e arredonde o resultado para quatro casas decimais. Para um par de velas de tutorial que começam em 21 de dezembro de 2025, às 00:05 UTC, o resultado é 29,6723. Os picos individuais das velas podem ocorrer em momentos diferentes, portanto, sua razão não produz o valor máximo do índice.

Veja também [Cálculo do Índice no Diagrama](../strategies/using_visual_designer/elements/data_sources/index.md) e [Índice em Hydra](../../hydra/instruments_and_boards/index.md).

![Verificação da fórmula da razão entre os preços de dois ativos](../../../images/designer-index-expression.png)
