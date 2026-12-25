# Painel de registos

Para simplificar a monitorização do funcionamento do programa, existe um painel especial **Registos**. Este painel apresenta mensagens de todas as fontes, estratégias e ligações. No painel **Registos**, o aninhamento das fontes é apresentado como uma árvore. Cada nó pai contém mensagens de todas as fontes aninhadas, e assim sucessivamente, até ao nível mais baixo. Para estratégias, esta hierarquia permite ver estratégias filhas. Para abrir o painel **Registos**, tem de premir o botão **Registos** no separador **Geral**.

![Designer Painel de registos 01](../../../images/designer-panel-logs-01.png)

## Como encontrar a causa de um início falho

Anote o horário de início. Na árvore de registros, selecione a estratégia desejada e ative a exibição de erros. Encontre a primeira mensagem após o início. Por exemplo, se as datas estiverem invertidas, corrija o início e o fim do período e repita o cálculo. A mensagem anterior permanece no registro, por isso confira o horário da nova tentativa. Uma tabela de negócios vazia, por si só, não indica erro.

![Erro no registro da estratégia selecionada](../../../images/designer-strategy-log.png)

## Ver Também

[Carteiras](portfolios.md)
