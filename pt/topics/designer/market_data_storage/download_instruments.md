# Transferir instrumentos

Ao clicar no botão **Transferir instrumentos** ![Transferir instrumentos](../../../images/designer-download-instruments-button.png), abre-se a janela **Transferir instrumentos**. Para transferir um instrumento, introduza o código do instrumento ou selecione a opção **Todos**, escolha a fonte de dados e clique em **Confirmar**. O [Designer](../../designer.md) começa a procurar instrumentos na fonte selecionada. Todos os instrumentos encontrados são adicionados à lista de instrumentos no painel **Todos os instrumentos**. Se o armazenamento for selecionado como fonte e já contiver instrumentos transferidos, o [Designer](../../designer.md) encontrará todos os instrumentos disponíveis nesse armazenamento. Isto pode ser útil quando o histórico de um instrumento já foi transferido e copiado para a pasta de armazenamento. Por predefinição, o [Designer](../../designer.md) usa o seu próprio armazenamento; por isso, se guardou dados noutra pasta, preste atenção ao caminho do armazenamento e ao formato dos dados (bin ou csv).

![Designer Transferir instrumentos 00](../../../images/designer-download-instruments-00.png)

Ao clicar no botão **Adicionar ligação**, abre-se a janela [Definições de ligações](../connections_settings.md).

## Verifique se os detalhes do instrumento foram salvos

Em **Dados de mercado**, selecione a conexão e defina o código do instrumento, por exemplo `BTCUSDT`. Verifique o diagrama e a bolsa de negociação. Para um par de spot no exemplo, `BTCUSDT@BNB` é usado. Salve o instrumento encontrado e registre o passo de preço, passo e volume mínimo.

Desconecte a fonte de dados, reabra o aplicativo com a conexão automática desabilitada e localize o ID completo do instrumento na lista local. Uma segunda busca pode não retornar novas entradas se o instrumento já estiver na lista.

![Ativos encontrados pela conexão](../../../images/designer-lookup-result.png)

## Consulte também

[Criar instrumento](create_instrument.md)
