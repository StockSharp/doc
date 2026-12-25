# Negócios por estratégia

![Designer Estratégia de transação 00](../../../../../../images/designer-trades-strategy-00.png)

O cubo é usado para obter todos os negócios da estratégia.

## Conectores de entrada

- **Instrumento** - o instrumento para o qual precisa de obter negócios. Se o instrumento não for passado, então os negócios de todos os instrumentos da estratégia são transferidos para a saída.

## Conectores de saída

- **Negócios** – negociações ocorrendo no instrumento especificado. Eles podem ser exibidos usando o elemento **Painel de gráfico**.

## Abertura e fechamento de operações

Mostre o fluxo no gráfico e associe os números de ordem com a tabela **Negócios**. Para [proteção de posição](../positions/protect.md), utilize a saída especificamente na ordem de abertura. Se todas as execuções da estratégia forem direcionadas para a proteção, suas próprias operações de fechamento retornarão ao input.
