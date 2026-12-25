# Primeiros passos

Como exemplo, será considerada a estratégia SMA.

Para executar o teste no histórico, deve selecionar uma estratégia cujo esquema será testado no histórico. A estratégia é selecionada no [Painel de esquemas](../user_interface/schemas.md), na pasta da estratégia, fazendo duplo clique na estratégia pretendida.

Antes do teste, carregue os dados de mercado (instrumentos, velas, negócios por tick e\/ou livros de ordens). Isto é descrito em [Armazenamento de dados de mercado](../market_data_storage.md).

Ao mudar para o separador com uma estratégia, o separador **Backtest** abre automaticamente no **Friso**. Nele, defina o período de teste (**De** e **Até**), selecione o instrumento no campo **Instrumento** e, nos campos **Armazenamento** e **Formato**, o armazenamento de dados de mercado ([Armazenamento de dados de mercado](../market_data_storage.md)) e o formato em que está gravado.

No exemplo com a estratégia SMA são usados os seguintes parâmetros:

1. Instrumento BTCUSDT@BNBFT
2. Período de 01.03.2024 a 31.03.2024
3. Armazenamento no qual foram carregadas as velas deste instrumento para este período
4. Formato do armazenamento **Binário**

A própria estratégia constrói duas médias móveis sobre velas de cinco minutos — **SMA 10** e **SMA 80** — e negoceia com o volume definido pelo cubo **Vol = 1** do esquema.

![Designer Exemplo de testes históricos 00](../../../images/designer-example-of-backtesting-00.png)

Depois de configurar todos os parâmetros necessários, inicie o teste da estratégia clicando no botão ![Designer Interface de testes históricos 01](../../../images/designer-interface-backtesting-01.png).

Durante ou após o teste, pode ver gráficos e tabelas com a informação do teste.

![Designer Exemplo de testes históricos 02](../../../images/designer-example-of-backtesting-02.png)

O gráfico mostra que os negócios ocorrem no cruzamento das médias móveis, conforme previsto pela estratégia.

![Designer Exemplo de testes históricos 03](../../../images/designer-example-of-backtesting-03.png)

No gráfico **Posições (gráfico)** vê-se que a posição da estratégia alterna entre 0 e 1: a estratégia compra quando a média curta cruza a longa de baixo para cima e fecha a posição no cruzamento inverso.

![Designer Exemplo de testes históricos 04](../../../images/designer-example-of-backtesting-04.png)

O gráfico **P\/L** mostra como variaram os lucros e as perdas da estratégia durante o teste, bem como a comissão.

## Como comparar duas execuções

Defina o período, a série, o instrumento e o volume inicial. Registre o horário e o preço da primeira execução, o número de transações e a posição no final do teste histórico. Altere apenas o período da média móvel curta. Aguarde a conclusão do segundo teste histórico e compare as mesmas métricas.

No gráfico, localize primeiro a vela onde as linhas mudaram sua posição relativa. Em seguida, na tabela de negociações, localize a primeira execução após o sinal. Com base em um único ponto de interseção, é impossível determinar既 o preço real de entrada ou o resultado da segunda rodada.

## Compare dois períodos de média móvel

Execute o **Sma** no nível de minutos `SBER@MICEX` para 2 de dezembro de 2021, com períodos 10 e 80. Para a fonte de cinco minutos, marque as caixas **Apenas formados** e **Intervalo de tempo menor**. Registre o momento do cruzamento, o preço de execução e a posição restante.

Mude apenas 10 para 5. No tutorial, ambos os testes históricos terminam com uma posição de +1. Com um volume de 1 e comissão nula, os resultados são 1,63 e 1,24, respectivamente. Para verificar, retorne o período para 10 e execute novamente o teste. Quando [exportar](../export_import/export.md), salve também as condições da simulação, se desejar reproduzir os resultados em outro aplicativo.

![Cruzamento de duas médias móveis no período selecionado](../../../images/designer-sma-comparison.png)

## Conteúdo recomendado

[Execução real](../live_execution/getting_started.md)
