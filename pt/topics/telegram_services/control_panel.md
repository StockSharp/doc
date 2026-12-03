# Painel de Controlo

Um serviço para gerir estratégias e robôs de negociação através de um bot do Telegram.

Para configurar, conclua previamente o [processo de autorização do bot](authorization.md).

Depois disso, o bot está pronto para utilização. Em seguida, para que o bot comece a ver as suas estratégias, precisa de:

 - Ao usar o programa [Designer](../designer.md), ativar o modo remoto no painel Nuvem:

  ![Painel de Controlo 01](../../images/designer-ribbon.png)

  Todas as estratégias executadas em modo ao vivo serão automaticamente transferidas para o bot do Telegram, e poderá controlá-las a partir do seu telefone.

  No [StockSharpBot](https://t.me/StockSharpBot), selecione o comando /apps para ver uma lista de todos os programas:

  ![Painel de Controlo 02](../../images/telegram-control-apps.png)

  Depois de selecionar o programa pretendido, pode ver as estratégias e os respetivos controlos:

  ![Painel de Controlo 03](../../images/telegram-control-app.png)

  ![Painel de Controlo 04](../../images/telegram-control-strategies.png)

  ![Painel de Controlo 05](../../images/telegram-control-strategy.png)

 - Ao usar o [Shell](../shell.md), ative na barra de comandos da janela principal o interruptor **Remotamente** e permita o controlo remoto nas definições das estratégias necessárias. Isto está descrito em detalhe na secção [Controlo remoto](../shell/remote_control.md).
 - Ao usar o [Hydra](../hydra.md), execute ações semelhantes às do [Designer](../designer.md). A integração com o [Hydra](../hydra.md) permite gerir a transferência de dados de mercado e monitorizar estatísticas quantitativas.

  ![Painel de Controlo 06](../../images/telegram-hydra.png)
  ![Painel de Controlo 07](../../images/telegram-hydra-statistics.png)

 - Ao usar o [S#](../api.md), pode integrar usando o código do [Shell](../shell.md). Graças ao facto de o [S#](../api.md) ser multiplataforma, os seus robôs podem ser executados em qualquer sistema operativo.
