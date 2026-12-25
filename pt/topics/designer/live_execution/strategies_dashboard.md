# Painel de estratégias

Ao clicar no botão **Painel** ![Designer Painel de estratégias 00](../../../images/designer-panel-strategies-00.png) no separador **Ao vivo**, abre-se o painel **Ao vivo**.

![Designer Painel de estratégias 01](../../../images/designer-panel-strategies-01.png)

O painel **Ao vivo** é uma tabela que apresenta todas as estratégias adicionadas a **Ao vivo**. No painel **Ao vivo**, pode ver o estado atual da estratégia e executar ou parar a estratégia usando os botões ![Designer Painel de circuitos 02](../../../images/designer-panel-circuits-02.png), ![Designer Painel de circuitos 03](../../../images/designer-panel-circuits-03.png).

Por cima da tabela estão os botões **Iniciar tudo** e **Parar tudo**, que iniciam e param de uma só vez todas as estratégias da tabela, e **Configurações** da estratégia selecionada: a janela de definições do seu controlo remoto, a mesma que abre o botão de definições na linha da estratégia.

![Designer Painel de estratégias 02](../../../images/designer-panel-strategies-02.png)

- A primeira coluna é responsável por iniciar/parar a estratégia.
- A segunda coluna destina-se às definições da estratégia.
- **Em linha** indica se todos os indicadores da estratégia estão formados e se todas as subscrições transitaram para um [estado](../../api/market_data/subscriptions.md) **Em linha**.
- **Negociação** permite alterar as operações disponíveis. Por exemplo, proibir a abertura de novas posições ou o aumento de posições existentes.
- **Posição** mostra a posição atual para o instrumento da estratégia. Clicar no botão da cruz fecha a posição.
- As outras colunas apresentam as estatísticas de negociação atuais da estratégia.

Fazer duplo clique numa linha selecionada abrirá o painel com a estratégia.

## Verificar por início duplicado

Conecte-se ao ambiente de demonstração e selecione a linha `Sample candles`. Execute apenas esta instância. Após a primeira atualização do gráfico, pare a execução, aguarde a mudança de estado e reinicie. Compreenda o tempo da última vela, a composição da área e o número de execuções. A segunda tentativa deve funcionar sem a necessidade de reabrir a aba.

Os comandos **Iniciar tudo** e **Parar tudo** aplicam-se a múltiplas linhas. Para verificar uma instância individual, utilize suas ações específicas. Após a conclusão, verifique **Ordens**, **Negócios** e **Posições**.

![Estratégia de demonstração em execução no painel](../../../images/designer-demo-strategy.png)

## Conteúdo recomendado

[Exemplo de execução ao vivo](live_execution_sample.md)
