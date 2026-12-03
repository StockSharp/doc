# Alertas

Um serviço para enviar mensagens de aplicações (como o [Designer](../designer.md) ou o seu próprio programa personalizado) para canais ou grupos privados e públicos no Telegram.

Para configurar:

1. Conclua o [processo de autorização do bot](authorization.md).

2. Crie um canal ou grupo (privado ou público).

   ![Criação de um canal no Telegram](../../images/telegram-create-channel.png)
   ![Escolha do tipo de canal no Telegram](../../images/telegram-channel-type.png)

3. Adicione o bot [StockSharpBot](https://t.me/StockSharpBot)

   ![Adição do bot ao Telegram](../../images/telegram-add-bot.png)

4. Torne-o administrador

   ![Definição do bot como administrador no Telegram](../../images/telegram-make-admin.png)

5. Permissões necessárias para a operação correta

   ![Permissões para o bot do Telegram](../../images/telegram-bot-permissions.png)

6. Escreva a palavra especial **activate** no canal ou grupo

   ![Ativação do canal no Telegram](../../images/telegram-activate-channel.png)

7. Se for bem-sucedido, receberá uma resposta

   ![Confirmação de ativação do canal no Telegram](../../images/telegram-channel-activated.png)

O canal que criou está agora disponível para as suas estratégias e robôs de negociação:

  - Ao usar o [Designer](../designer.md), clique na lista de canais no painel superior:

  ![Captura de ecrã de Alertas](../../images/designer-ribbon-channels.png)

  Na janela que aparece, verá listas de todos os canais e grupos onde ativou o bot:

  ![Lista de canais no Telegram](../../images/telegram-list-channels.png)

  Premir o botão com o ícone do Telegram enviará uma mensagem de teste. Se for recebida, significa que tudo foi configurado corretamente.

  ![Envio de uma mensagem de teste pelo Designer](../../images/designer-test-message.png)

  *No tarifário gratuito, é adicionada uma linha com menção ao site StockSharp. Nos tarifários pagos, esta linha é removida.*

Abra as definições de uma estratégia em tempo real e selecione o canal de notificações nas definições remotas. Pode atribuir um canal do Telegram diferente a cada estratégia.

![Configurações remotas no Designer](../../images/designer-remote-settings.png)

- Noutros programas, as definições são feitas de forma semelhante ao [Designer](../designer.md). Por exemplo, no programa [Hydra](../hydra.md), pode configurar o registo de erros para a transferência de dados de mercado se o [Hydra](../hydra.md) estiver localizado num servidor e precisar de receber rapidamente informação sobre uma ligação que não está a funcionar.
- No caso do [Shell](../shell.md) ou do [S#](../api.md), pode ver o código que integra as suas estratégias com o serviço Telegram.
