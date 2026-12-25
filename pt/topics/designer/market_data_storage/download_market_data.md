# Transferir dados de mercado

Para obter os dados históricos do instrumento, selecione o instrumento necessário na lista **Todos os instrumentos** e mova-o para a lista **Ativo**. Defina o período dos dados históricos, selecione o tipo e o período para velas e clique no botão **Iniciar**. Todos os dados serão guardados no [Armazenamento de dados de mercado](../market_data_storage.md).

Quando a transferência terminar, junto ao botão **Iniciar** aparecerá o seu resultado: **Executado**, **Operação cancelada** ou **Falhou** com a causa do erro.

![Designer Início rápido 02](../../../images/designer-quick-start-02.png)

## Carregar um dia de dados do Hydra

Em Hydra, selecione a fonte **Binance-History**, o instrumento `BTCUSDT@BNB` e velas de cinco minutos. Para um dia, defina a data para 21 de dezembro de 2025, nas duas bordas da tarefa. Desative a continuidade em tempo real. Especifique uma pasta separada, formato binário e aguarde a conclusão do carregamento.

No Designer, abra **Dados de mercado**. Selecione a mesma raiz, formato e bolsa de negociação. Na data requerida, verifique a marcação na coluna **m5**. Antes de comparar com o registro, converta os horários para uma única zona horária.

![Ativo e tipo de dados em uma tarefa do Hydra](../../../images/designer-hydra-history.png)
