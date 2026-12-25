# Estatísticas

O componente **Estatísticas** é uma tabela agrupada por categorias: P/L, negócios, posições, ordens. As estatísticas ajudam a avaliar a correção e o desempenho da estratégia. Por exemplo, a estratégia de exemplo SMA não pode ter mais do que 1 posição. As estatísticas também ajudam a avaliar o desempenho da estratégia por outros parâmetros qualitativos, como drawdown máximo, drawdown relativo, fator de recuperação, etc.

![Captura de ecrã de Estatísticas](../../../../images/designer-statistics-00.png)

## Por que pode haver mais execuções do que negociações fechadas?

No exemplo com cruzamento de média móvel, obtiveram-se dez execuções. Nas estatísticas, registram-se três operações lucrativas e seis operações com perda. No final do teste, a posição não é nula. A última posição aberta ainda não foi fechada.

Neste teste histórico, o resultado efetivo é igual a −0,76, a reavaliação da posição é +0,95 e a comissão é nula. O valor total é +0,19. Compare com o último ponto no [gráfico de lucro e perda](pnl_equity.md). Com preenchimentos parciais, o número de linhas na tabela de negócios não indica o número de posições fechadas.

## Verifique o resultado de uma posição fechada

Verifique que o volume de compra seja igual ao volume de venda e que a posição final seja zero. Calcule o resultado com base nos preços de execução e subtraia a comissão. Compreenda com o lucro líquido. Duas execuções podem resultar em uma mesma operação fechada.

No exemplo de controle, vender três ações a um centavo a mais altera o resultado de 1,39 para 1,42, mantendo a comissão inalterada. Para verificar a queda no lucro, compare os valores em unidades idênticas.

![Lucro líquido, comissão e queda máxima](../../../../images/designer-closed-statistics.png)

## Ver Também

[Depuração](../../backtesting/debugging.md)
