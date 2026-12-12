# Instalar e remover aplicações

Na guia **Aplicativos** do [Installer](../installer.md), você pode instalar um aplicativo junto com seus conectores. O exemplo do [Hydra](../hydra.md) mostra como escolher os conectores durante a instalação e alterar a seleção depois.

## Catálogo

Em **Instalado**, você encontra os aplicativos instalados neste computador e suas versões. Procure o Hydra em **Disponível**. Passe o ponteiro sobre um conector no catálogo para ver o link **Como instalar?**

![Catálogo de aplicativos com o guia de instalação da Binance](../../images/installer-select-app.png)

Abra o menu ao lado do funil em **Disponível**. As alterações nas categorias entram em vigor imediatamente. **Todos** seleciona todas as categorias e **Limpar** desmarca todas elas. Os aplicativos instalados continuam visíveis.

![Seleção das categorias de produtos disponíveis](../../images/installer-category-filter.png)

## Contrato de licença

Se o contrato de licença aparecer na parte inferior da janela após o acesso, leia o contrato e marque a caixa para aceitá-lo. Basta fazer isso uma vez.

## O que fazer com o produto

Passe o ponteiro sobre o Hydra e clique na seta para baixo de **Instalar**. Você pode marcar ações para vários aplicativos. Clique de novo no mesmo botão para desfazer uma seleção. Clique em **Continuar**.

![Hydra selecionado para instalação](../../images/installer-download.png)

## Assistente

**1. Confira as opções.** Em **Configurações de instalação**, escolha uma pasta vazia para uma nova instalação, confira a versão e decida se deseja criar um atalho.

**2. Escolha os conectores.** Se houver plugins disponíveis para o aplicativo, todos aparecem marcados em **Plugins**. Desmarque os que não precisa ou use a caixa ao lado do nome do grupo para alterar o grupo inteiro. Alterar a seleção de FIX em um grupo altera a seleção em todos os outros.

![Binance, OKX, Plaza e FIX selecionados para o Hydra](../../images/installer-installation-directory.png)

**3. Confira a lista.** Clique em **Próximo**. Neste exemplo, a lista mostra os quatro conectores Binance, OKX, Plaza e FIX e suas versões. FIX aparece uma única vez. Clique em **Voltar** para alterar a seleção ou em **Executar** para iniciar a instalação.

![Pasta, versão do Hydra e quatro conectores antes da instalação](../../images/installer-installation-summary.png)

**4. Confira o resultado.** Se clicar em **Voltar** ou **Fechar** durante a instalação, o assistente pedirá que confirme o cancelamento. Uma marca verde e a lista dos componentes instalados indicam que a instalação foi concluída com êxito. Clique em **Fechar** para voltar ao catálogo. Em caso de erro, consulte os [registros](logs.md).

![Instalação bem-sucedida do Hydra e dos conectores selecionados](../../images/installer-installation-complete.png)

### Adicionar ou remover um conector depois da instalação

Em **Instalado**, selecione **Reparar** na linha do aplicativo e clique em **Continuar**.

![Botão de reparo na linha do aplicativo instalado](../../images/installer-repair-app.png)

Para alterar apenas os plugins, desmarque a primeira caixa, que controla o reparo do aplicativo principal. Marque os novos conectores e mantenha selecionados os que deseja conservar. **Se desmarcar um conector instalado, ele será removido.** O exemplo adiciona Bithumb aos quatro anteriores. Clique em **Próximo**, confira a lista e clique em **Executar**.

![Inclusão de Bithumb sem reinstalar o Hydra](../../images/installer-change-connectors.png)

### Desinstalar um aplicativo

Clique em **Excluir** e em **Continuar**. Se o assistente oferecer a opção de excluir a pasta de dados, deixe a caixa desmarcada para manter as configurações e os dados baixados. Confira a lista e clique em **Executar**.

![Botão para remover o aplicativo instalado](../../images/installer-remove-app.png)

**Veja o [tutorial em vídeo](videos/install_and_remove_apps.md)**

## Conteúdo recomendado

[Atualizar aplicações](update_apps.md)

[Registros](logs.md)
