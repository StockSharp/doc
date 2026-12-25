# Tempo real

O separador **Tempo real** gere as estratégias lançadas em negociação.

![Captura de ecrã de Tempo real](../../../images/shell-real-time-00.png)

Para operar em tempo real, primeiro [configure a conexão](../connections_settings.md) e conecte-se ao mercado.

Clique na engrenagem na linha da estratégia, na parte superior. Os parâmetros e as regras de risco aparecem no canto inferior esquerdo. À direita ficam o gráfico, as estatísticas, os lucros e perdas, as ordens, as execuções e o monitoramento.

## Primeira execução em uma conta de demonstração

1. Certifique-se de que os futuros estão selecionados e o modo **Demonstração** está habilitado para a conexão com a Binance. Na área [geral](common.md), verifique se os dados da bolsa chegaram.
2. Clique **+**, selecione **Estratégia SMA** e confirme a seleção. Digite `BTCUSDT@BNBFT`. Clique no ícone de lupa na célula **Portfólio** e selecione a conta de demonstração. O nome da bolsa na pesquisa filtra apenas a lista. O modo de operação é definido nas configurações de conexão.
3. Verifique o volume, o passo e os limites para este contrato específico. No exemplo, o volume é `0,003`, o intervalo é de 15 minutos e os períodos para as médias móveis são 80 e 30. Antes de começar, verifique a posição e as ordens ativas.
4. Clique no triângulo verde. Verifique a mensagem de inicialização e espere que as velas apareçam. Os dados do portfólio nas capturas de tela estão ocultos.

![SMA em conta de demonstração com as velas carregadas](../../../images/shell-live-start-00.png)

Um sinal pode não aparecer durante um período curto. No nosso exemplo, as velas chegaram, mas os contadores de ordem e de negociação permaneceram zerados. Quando operações estão presentes, verifique-as nas abas selecionadas pela estratégia e na área [geral](common.md).

Clique no quadrado vermelho e verifique a mensagem de parada. O gráfico continuará visível. Confira a posição restante e as ordens ativas. Ao terminar de trabalhar com a bolsa, clique em **Desconectar** separadamente.

![Estratégia parada com a conexão ativa](../../../images/shell-live-stop-00.png)

## Botões

| Botão | O que faz |
|---|---|
| **Atualizar** | volta a ler a lista de estratégias |
| **Adicionar** | abre a janela de seleção de estratégia |
| **Excluir** | retira a estratégia selecionada da área |
| **Iniciar** | inicia a estratégia selecionada em negociação |
| **Parar** | para-a |

## Tabela de estratégias

Cada linha é uma estratégia. As colunas mostram o seu estado e o seu resultado:

| Coluna | O que mostra |
|---|---|
| **Estado** | Estado da estratégia e botões de início/parada desta linha |
| **Ação** | Gear abre as configurações dessa instância |
| **Online** | se a estratégia recebe dados em tempo real |
| **Negociação** | modo de negociação da estratégia |
| **Nome** | nome dado ao adicioná-la |
| **Portfólio**, **Instrumento** | com o que negoceia |
| **Posição** | posição atual |
| **Quantidade de ordens**, **Número de negócios** | quantas ordens foram registadas e quantos negócios foram realizados |
| **Alteração de P&L**, **P&L (gráfico)** | lucros e perdas e a sua evolução |
| **Lucro realizado**, **Lucro não realizado** | parte fechada e aberta do resultado |
| **Erro** | último erro da estratégia, se tiver havido |

## Adicionar uma estratégia

Clique no verde **+** no painel superior. Na janela **Modelos**, selecione uma estratégia pronta ou modelo de código. O botão **Importar** permite que você adicione um [diagrama do Designer](../run_strategies_from_designer.md). Atribua um nome claro à instância e clique em **OK**.

![Modelos do Shell com C# e Strategy.cs selecionados](../../../images/shell-code-templates.png)

### Como diferenciar duas cópias de SMA

Primeiro, realize uma verificação no modo de simulação. Adicione a **Estratégia SMA** duas vezes. Na segunda linha, clique no ícone de engrenagem e altere o período curto de 30 para 20. Abra o ícone de engrenagem na primeira linha e verifique que o período permanece 30. É difícil distinguir entre cópias com nomes de aba idênticos. É melhor atribuí-las a nomes diferentes no início.

![Duas instâncias da SMA e configurações da primeira linha](../../../images/shell-instance-settings.png)

Para iniciar uma instância, clique no triângulo verde à esquerda de sua linha. Clique no quadrado vermelho ao lado para parar essa instância. Verifique o estado da segunda linha. Se a conexão estiver ativa, verifique **Ordens** e **Posições** na [área compartilhada](common.md). Parar uma estratégia, por si só, não confirma que a posição foi encerrada e que todas as ordens foram canceladas. Após a reconexão, aguarde os dados atualizados para o mesmo portfólio.

## Como definir o agendamento

Nos parâmetros da estratégia, selecione **Horário de trabalho** e clique no botão de elipses. O agendador em **Tempo real** utiliza UTC. Considere a diferença entre UTC e o horário local.

1. Defina a data final do período na primeira lista e clique em **Adicionar**. Selecione o período criado.
2. Abaixo da lista ao lado, defina o início e o fim do intervalo. Clique em **Adicionar** sob os campos de horário. No exemplo, um dia normal vai das 09:00:00 às 17:59:59.
3. Para o domingo curto, selecione **Monday** e adicione-o à lista de dias especiais no período. Clique na nova linha e, na coluna adjacente, adicione um horário específico entre 10:00:00 e 15:59:59. O grupo direito permite definir uma exceção para uma data específica.
4. Clique em **OK**. Para verificar, reabra a janela, selecione um período, depois Segunda-feira. Antes de selecionar a linha, a lista de intervalos está vazia.

![Horário normal com um intervalo próprio para segunda-feira](../../../images/shell-schedule-00.png)

O cronômetro verifica o tempo a cada 30 segundos. O início automático é possível durante o primeiro minuto do intervalo. Se o Shell for aberto às 09:05 enquanto o intervalo começa às 09:00, este minuto já passou. Fora do intervalo de funcionamento, o cronômetro para a estratégia em execução. Desmarcar a opção desativa esses comandos.

## Conteúdo recomendado

[Comum](common.md)

[Emulação](emulation.md)
