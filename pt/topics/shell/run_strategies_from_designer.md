# Executar estratégias a partir do Designer

O [Shell](../shell.md) consegue executar estratégias criadas no [Designer](../designer.md) e exportadas através da [Exportação](../designer/export_import/export.md) de estratégias. Para isso não é preciso escrever código: o esquema é executado pelo mesmo motor que no Designer.

## Importação

Primeiro, abra [Simulação](user_interface/emulation.md), clique no verde **+** no painel superior e selecione **Importar** na janela **Modelos**.

![Modelos do Shell com C# e Strategy.cs selecionados](../../images/shell-code-templates.png)

Selecione o ficheiro do esquema exportado do Designer. Aparece na lista junto às estratégias incluídas, com o nome que tinha no Designer. Junto à lista é mostrado como terminou a importação: esquema importado, importação cancelada ou importação falhada com a indicação da causa.

![Esquema de duas médias importado do Designer ao lado das estratégias integradas](../../images/shell-designer-import-00.png)

Os diagramas importados são salvos no diretório de dados do Shell e permanecem na lista após o reinício. Para reexecutar um diagrama, selecione o diagrama já adicionado.

Se, após a re-importação, for indicado que a estratégia já está registrada, clique com o botão direito na linha existente. No caso de erro de carregamento, leia a mensagem de erro completa. Para blocos personalizados e elementos compostos, verifique se seus tipos e dependências estão disponíveis para a assembly de recepção. É conveniente re-importar em um perfil limpo onde seus modelos antigos não estejam presentes.

## Arranque

Execute o diagrama como uma estratégia integrada. Selecione-o e clique em **OK**. Na aba **Parâmetros**, informe o instrumento, a carteira, o volume e os parâmetros do diagrama. Clique em **Iniciar**.

Na área [Emulação](user_interface/emulation.md), o esquema é executado no histórico e dá as mesmas estatísticas, o mesmo gráfico e as mesmas listas de ordens e negócios que qualquer outra estratégia.

## Exemplo de verificação

No exemplo do `Designer_Sma`, seleciona-se o `BTCUSDT@BNBFT`, o portfólio `backtest` e um volume de 1. A partir do diagrama, obtêm-se velas de cinco minutos e períodos de 10 e 80. Esses valores são diferentes dos utilizados na estratégia SMA integrada [no primeiro teste](user_interface/emulation.md).

Antes da comparação, defina o mesmo passo de preço para o instrumento em ambas as aplicações. No exemplo abaixo, o passo é 0,01. Salve os parâmetros e reabri-los. Verifique dois campos: o total **Volume** e o parâmetro do diagrama `Vol`. Ambos devem permanecer 1.

![Volume do esquema igual a um e execuções correspondentes](../../images/shell-scheme-volume.png)

Abra **Meus negócios** e compare as primeiras execuções com o diagrama original. Na imagem, o horário é horário de Moscou. A primeira compra às 21:21 corresponde às 18:21 UTC.

| Hora UTC | Negócio | Preço | Volume no Designer | Volume no Shell |
| --- | --- | ---: | ---: | ---: |
| 01.03.2024 18:21 | Compra | 61 990,60 | 1 | 1 |
| 02.03.2024 00:26 | Vender | 62 396,78 | 1 | 1 |

Compare o mesmo intervalo. De 1 de março até 00:00 UTC em 31 de março no diagrama original e em duas execuções do Shell, todas as 180 operações coincidiram em tempo, direção, preço e volume. Se toda a data de 31 de março for habilitada no Designer, cinco operações adicionais aparecerão no final da lista.

No caso de discrepâncias, mantenha a estratégia no modo de emulação. Se o perfil antigo já contém um volume de 10, embora o autor do diagrama tenha especificado 1, corrija conforme o diagrama original e reexecute o teste. O número de operações em volumes diferentes pode coincidir.

## Conteúdo recomendado

[Criar estratégia](create_strategy.md)

[Tempo real](user_interface/real_time.md)
