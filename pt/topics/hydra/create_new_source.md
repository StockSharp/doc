# Criar nova fonte

Para adicionar a sua própria fonte, tem de criar o seu próprio [IMessageAdapter](xref:StockSharp.Messages.IMessageAdapter). A forma de o fazer é descrita em [Criar o seu próprio conector](../api/connectors/creating_own_connector.md). Depois de o criar, tem de adicionar o ficheiro dll resultante à pasta com o [Hydra](../hydra.md).

## Teste sua fonte de dados

Para a primeira verificação, é suficiente usar um adaptador que leia velas pré-formadas de um dia a partir de um arquivo local. Descreva o instrumento, a bolsa, o passo de preço e o passo de volume. Ao buscar, retorne instrumentos correspondentes com o identificador original da solicitação e conclua a busca mesmo que o resultado seja vazio.

Processar a assinatura para o intervalo selecionado. Ler linhas por hora de abertura em UTC e respeitar as bordas da solicitação. Para verificação, selecione um par e um dia na tarefa.

![Fonte Demo CSV com uma série de velas e datas limite](../../images/hydra-local-feed.png)

Pare a tarefa e revise o resultado através do [painel de vela](working_with_data/view_and_export/candles.md). Compare os timestamps dos primeiros e últimos registros, preços de fechamento e volumes com o arquivo original. Repita a verificação para a data para a qual não há registros no arquivo.
