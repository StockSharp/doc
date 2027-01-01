# Selecionar fonte

Para adicionar uma nova fonte de dados de mercado, abra o menu **Arquivo** e selecione a opção **Fontes**, ou prima o botão **Fontes** da barra de ferramentas.

![Arquivo → Fontes](../../../images/hydra-source-choose.png)

Abre-se a lista de fontes. É possível marcar várias de uma só vez (com um clique na caixa ou no nome) e premir **Adicionar selecionados**.

![Fontes • ByBit](../../../images/hydra-source-add.png)

Você pode adicionar a mesma fonte mais de uma vez. Cada instância tem sua própria lista de instrumentos, datas e configurações de conexão. Para distinguir as tarefas, dê um nome a cada uma em **Geral → Cabeçalho**.

![ByBit A / ByBit B](../../../images/hydra-two-sourse.png)

Para que a fonte transfira dados depois de clicar no botão **Iniciar**, esta deve estar ativada. Para isso serve o interruptor ![Hydra fonte ligar desligar](../../../images/hydra-source-on-off.png): cada fonte tem-no no painel **Tarefas** e também existe por cima da tabela de instrumentos da fonte (**Ativado**). A fonte pode ser ativada antes ou depois de adicionar instrumentos.

Uma fonte desnecessária elimina-se com o comando **Excluir** do menu de contexto da fonte no painel **Tarefas**.

Marque **Conexão** no painel à direita para exibir as configurações do conector. No ByBit, aparecem a chave, o segredo, o modo de demonstração, os segmentos de mercado e o endereço. As opções variam de acordo com a fonte.

![ByBit • Conexão](../../../images/hydra-setting-source-button.png)

As definições comuns a todas as fontes encontram-se no item [Definições comuns de ligação](common_connection_settings.md).

Cada ligação tem as suas próprias características. A ligação [Lista de conectores](../data_sources.md) fornece uma lista de conectores e respetivas definições.

**Ver [tutorial em vídeo](../videos/sources_samples.md)**

## Duas instâncias da mesma fonte

Na imagem, **ByBit A** está ativada e **ByBit B** está desativada. Ao clicar em **Iniciar**, somente a primeira tarefa será iniciada. Você pode alternar entre as abas para consultar outra tarefa sem alterar seu estado.
