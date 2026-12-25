# Armazenamento de dados de mercado

A mesma estratégia pode ser associada a [armazenamentos de dados diferentes](market_data_storage/getting_started.md). Antes de comparar os resultados, certifique-se de que as raízes dos pastas são diferentes e que a data e o tipo de dados necessários estão marcados em ambas as calendárias. Para carregar dados do Hydra, comece com [um dia completo](market_data_storage/download_market_data.md).

O armazenamento de dados históricos foi concebido para carregar dados de mercado (instrumentos, velas, negócios por tick e livros de ordens) de várias fontes e armazená-los num armazenamento local ou remoto. O [Designer](../designer.md) pode usar fontes tanto de dados históricos como de dados em tempo real ([Conectores](../api/connectors.md)). Depois, a informação armazenada fica disponível para utilização por estratégias de negociação.

Para abrir o separador **Dados de mercado**, mude para o separador **Geral** e clique no botão **Dados de mercado**. A área **Dados de mercado** está dividida em três áreas. A área da esquerda contém a lista de todos os instrumentos recebidos de todas as fontes que alguma vez foram ligadas. As áreas centrais contêm os instrumentos ativos. Com estes instrumentos, pode transferir ou ver o histórico transferido. A área da direita apresenta os dados disponíveis para o instrumento selecionado na zona central, e também pode transferir dados usando o instrumento selecionado.

![Designer Repositório de dados históricos 00](../../images/designer-repository-of-historical-data-00.png)

Selecione o instrumento na lista **Ativos**. À direita, escolha o armazenamento de dados históricos ou [crie um](market_data_storage/getting_started.md). O painel mostra os dados disponíveis para o instrumento selecionado.

## Como escolher um dia para testes

Abra o painel de dados de mercado. Selecione a unidade de armazenamento, o formato dos dados, o instrumento e a bolsa. Localize a série no calendário e confira a data nessa linha. A existência de uma vela diária não garante que haja velas de um minuto para o mesmo dia.

Acesse as configurações do teste histórico e especifique o período separadamente. O calendário mostra a disponibilidade dos dados, enquanto os limites de cálculo são definidos pela estratégia. Ao recomeçar, certifique-se de que o intervalo no **Velas** corresponda à série verificada ou que seja selecionada uma fonte disponível para a construção.

## Conteúdo recomendado

[Introdução](market_data_storage/getting_started.md)
