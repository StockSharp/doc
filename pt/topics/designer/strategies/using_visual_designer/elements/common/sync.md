## Sincronização

![Designer sincronização 00](../../../../../../images/designer_sync_00.png)

O bloco Sincronização foi concebido para acumular e sincronizar dados de várias fontes (por exemplo, velas de diferentes instrumentos, diferentes períodos, combinações de velas e transações) e, posteriormente, emiti-los quando uma determinada quantidade for acumulada. Este bloco é útil para criar índices personalizados ou arbitragem.

## Conectores de entrada

- **Entrada**: Quando uma nova fonte de dados é ligada, são criados automaticamente um conector de saída correspondente e um novo conector de entrada. O número de valores de entrada é ilimitado.

## Parâmetros

- **Intervalo** determina a janela temporal a que pertence cada valor. Para completar um grupo, cada entrada ligada tem de fornecer um valor da mesma janela.
- **Limpar itens** limpa os valores de entrada guardados depois de emitir um grupo completo. Com a opção desativada, os últimos valores podem ser reutilizados na mesma janela.

## Exemplos de utilização

1. Criar um índice personalizado para várias ações, quando é necessário considerar diferentes séries temporais de várias fontes de dados.
2. Arbitragem entre diferentes mercados usando dados temporais sincronizados para identificar diferenças temporais de preços.

Neste exemplo, o bloco sincroniza as velas de cinco minutos de `ETHUSDT@BNBFT` e `BTCUSDT@BNBFT`. Os conversores extraem os preços de fecho e `a / b` envia para o gráfico o rácio entre ETH e BTC. Se faltar uma vela num intervalo, o gráfico fica sem um ponto nesse intervalo.

![Designer sincronização 01](../../../../../../images/designer_sync_01.png)
