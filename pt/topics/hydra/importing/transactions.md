# Transações

Para importar as suas transações, deve selecionar **Importar \=\> Transações próprias** no menu principal da aplicação.

![Captura de ecrã de Transações](../../../images/hydra-import-executions.png)

## O processo de importação das suas transações

1. Execute **Configurações de importação CSV**.

   Consulte a importação de [Velas](candles.md).
2. Configure os parâmetros de importação para os campos [S#](../../api.md).

   Consulte a importação de [Velas](candles.md).
3. Para pré-visualizar os dados, clique no botão **Pré-visualizar**.
4. Clique no botão **Importar**.

## Correlacionar uma ordem com sua execução

Associe o preço e o volume da ordem separadamente do preço e do volume do negócio. No exemplo, três linhas têm o mesmo número de ordem. Somente a segunda contém uma execução. O identificador da transação muda ao cancelar o saldo. Para saber quanto foi comprado, some os volumes executados com números de negócio distintos.

![Registro da ordem, execução parcial e cancelamento do saldo](../../../images/hydra-import-execution.png)

Para verificar a [posição](../working_with_data/view_and_export/positions.md), selecione o mesmo portfólio, instrumento e data. Um valor atual vazio significa que não foi passado neste registro. Um zero explícito significa que a posição tornou-se zero.
