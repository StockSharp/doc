# Início rápido

Inicie a aplicação instalada ou [construa o Shell a partir do código-fonte](installing_shell.md). Para o primeiro teste histórico, a história local e uma estratégia da distribuição são suficientes.

## Janela principal

No topo da janela, alternar entre as aba [Geral](user_interface/common.md), [Tempo real](user_interface/real_time.md) e [Simulação](user_interface/emulation.md). No fundo, abrir [Registros](user_interface/log.md) para verificar as mensagens da estratégia.

![Lista de estratégias, parâmetros da instância selecionada e painel de resultados](../../images/shell-run-workspace.png)

Tudo o que o Shell grava (as definições de ligação, a disposição das janelas, a lista de estratégias, os esquemas importados do Designer e o armazenamento local de cotações) está na pasta `Data` junto ao executável.

## Executar uma estratégia com dados históricos

1. Abra **Emulação** e clique no verde **+** no painel superior.
2. Selecione **Estratégia SMA** e clique em **OK**. Cada seleção adiciona uma instância separada.

![Modelos do Shell com C# e Strategy.cs selecionados](../../images/shell-code-templates.png)

3. Clique no engrenagem na linha da nova estratégia. No painel **Configurações**, abra **Parâmetros**. Verifique o instrumento, o portfólio `backtest`, o volume, o intervalo da vela e os períodos da média móvel.
4. Na aba **Histórico**, especifique o período, a pasta e o formato dos dados salvos. Volte à linha da estratégia e clique no triângulo verde à esquerda.
5. Aguarde o cálculo ser concluído. Na direita, abra **Meus negócios** e verifique a primeira operação com a etiqueta no gráfico. Se a lista estiver vazia, verifique [disponibilidade de histórico](user_interface/emulation.md).

Para testar sua própria lógica, [escolha um modelo de código e inicie o depurador](create_strategy.md).

## Ligação

Aceda às definições de ligação e selecione o conector necessário. Como configurar uma ligação está descrito em [Definições de ligações](connections_settings.md).

Em seguida, prima **Conectar**. O estado da ligação é apresentado na barra de estado e junto ao botão.

Depois de estabelecida a ligação, no separador [Comum](user_interface/common.md) aparecem as carteiras, os instrumentos, as ordens e os negócios próprios recebidos através da ligação.

![Shell comum 00](../../images/shell-common-00.png)

## Estratégia em negociação

Aceda ao separador [Tempo real](user_interface/real_time.md).

Na primeira execução, use a conta de demonstração. Adicione uma estratégia via **+**, selecione o instrumento e o portfólio para esta conexão específica. Verifique ordens abertas e posição. Execute apenas a linha necessária. O procedimento de encerramento e a reconciliação da conta são descritos na seção [Tempo real](user_interface/real_time.md).

## Conteúdo recomendado

[Comum](user_interface/common.md)

[Tempo real](user_interface/real_time.md)

[Emulação](user_interface/emulation.md)
