# Selecionar fonte

Para adicionar uma nova fonte de dados de mercado, abra o menu **Arquivo** e selecione a opção **Fontes**, ou prima o botão **Fontes** da barra de ferramentas.

![Hydra seleção de fonte](../../../images/hydra-source-choose.png)

Abre-se a lista de fontes. É possível marcar várias de uma só vez (com um clique na caixa ou no nome) e premir **Adicionar selecionados**.

![Hydra adicionar fonte](../../../images/hydra-source-add.png)

Também é possível adicionar várias instâncias da mesma fonte, por exemplo, duas **ByBit** com chaves diferentes ou com pastas diferentes para os dados transferidos. Cada instância é uma tarefa à parte no painel **Tarefas**. Para as distinguir serve o **Título** do separador **Geral** das definições da fonte.

![Captura de ecrã de Selecionar fonte 1](../../../images/hydra-two-sourse.png)

Para que a fonte transfira dados depois de clicar no botão **Iniciar**, esta deve estar ativada. Para isso serve o interruptor ![Hydra fonte ligar desligar](../../../images/hydra-source-on-off.png): cada fonte tem-no no painel **Tarefas** e também existe por cima da tabela de instrumentos da fonte (**Ativado**). A fonte pode ser ativada antes ou depois de adicionar instrumentos.

Uma fonte desnecessária elimina-se com o comando **Excluir** do menu de contexto da fonte no painel **Tarefas**.

As definições da fonte estão no separador **Configurações da tarefa**, à direita da tabela de instrumentos. No separador **Conexão** está o indispensável para que a fonte se ligue: chaves, endereço, etc.; no separador **Geral**, o resto. A ligação **Configurações avançadas** mostra todos os parâmetros da fonte, e não apenas os principais.

![Hydra botão de configuração da fonte](../../../images/hydra-setting-source-button.png)

As definições comuns a todas as fontes encontram-se no item [Definições comuns de ligação](common_connection_settings.md).

Cada ligação tem as suas próprias características. A ligação [Lista de conectores](../data_sources.md) fornece uma lista de conectores e respetivas definições.

**Ver [tutorial em vídeo](../videos/sources_samples.md)**

## Duas instâncias da mesma fonte

Atribua nomes diferentes às instâncias com base em seu propósito, por exemplo, "Arquivo de 5 minutos" e "Dia Atual". Para cada instância, verifique a lista de instrumentos, o período de tempo e a recuperação de dados em tempo real. Antes de iniciar, desative apenas a tarefa necessária. O nome na barra de título do painel aberto e a caixa de seleção na lista de tarefas correspondem a ações diferentes.
