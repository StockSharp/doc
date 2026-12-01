# Exportar a partir do Designer

O **Runner** permite executar estratégias criadas no [Designer](../designer.md). Esta é a forma mais conveniente de configurar o **Runner**, uma vez que todas as configurações são feitas visualmente.

Para exportar uma estratégia a partir do [Designer](../designer.md):

- Selecione a estratégia pretendida na árvore, clique nela com o botão direito e escolha o item de menu **Runner**:

  ![Designer exportação para Runner (1)](../../images/designer_runner_1.png)

- Na janela que se abre, selecione uma pasta de exportação vazia e pelo menos uma ligação. Também pode configurar os avisos e o controlo através do [Telegram](../telegram_services.md).

  ![Opções de exportação para o Runner no Designer](../../images/designer_runner_2.png)

  A caixa **Alertas** ativa as mensagens sobre o decorrer da negociação no canal do Telegram selecionado por baixo. A caixa **Bot** permite gerir a estratégia através do bot do Telegram (está disponível se a conta tiver robôs), e com as caixas **Ordens**, **Negócios**, **Posições** e **Patrimônio** por baixo dela escolhe-se o que o bot envia sobre esta estratégia.

Os seguintes ficheiros serão copiados para o diretório de exportação selecionado:

- connector.json - ficheiro que contém as definições de ligação
- params.json - ficheiro que contém os parâmetros da estratégia
- start.bat - ficheiro bat com uma linha de comandos já escrita para iniciar rapidamente o **Runner**
- strategy.json - ficheiro que contém a estratégia
- telegram.json - ficheiro que contém as definições de integração com o [Telegram](../telegram_services.md)
