# Primeiro arranque

No primeiro arranque, o Hydra propõe escolher as fontes de dados. Mais tarde, esta mesma janela abre-se com o botão **Fontes** da barra de ferramentas ou a partir do menu **Arquivo**.

![Fontes • ByBit](../../images/hydra-source-add.png)

Assinale as fontes necessárias: pode clicar tanto na caixa como no nome. Os filtros à esquerda reduzem a lista: mercado eletrónico, tipo de dados, custo; o campo **Procurar** pesquisa pelo nome. Como exemplo, assinalemos **ByBit** e premimos **Adicionar selecionados**.

Em seguida, abre-se uma janela igual com os utilitários, tarefas que não transferem dados, mas trabalham com os já transferidos: importação e exportação agendadas, conversão, cópia de segurança na nuvem. Mais informações sobre eles na secção [Utilitários](tasks.md). Se ainda não precisar de utilitários, prima **Cancelar**.

![Captura de ecrã de Primeiro arranque 1](../../images/hydra-tasks.png)

Para cada fonte adicionada, o Hydra pergunta se a deve ativar já. Uma fonte ativada transfere dados quando o botão **Iniciar** é premido; uma desativada é ignorada. Responda **Sim**.

A fonte aparece no painel **Tarefas** à esquerda e, no centro, abre-se o seu painel: a tabela de instrumentos; por baixo, as definições dos dados recebidos, e à direita, as definições de ligação.

![ByBit • Instrumentos, Conexão](../../images/hydra-quick-start-01.png)

## Instrumentos

> [!TIP]
> Os dados são transferidos apenas para os instrumentos adicionados à fonte.

Logo após ser adicionada, a fonte só tem o instrumento auxiliar **ALL@ALL**, «todos os instrumentos da fonte». Com ele são transferidos os dados que a fonte consegue fornecer de uma só vez para todos os seus instrumentos. Como exemplo, adicionemos o par à vista BTCUSDT.

1. Prima o botão **Adicionar instrumentos** ![Hydra botão Adicionar](../../images/hydra-add.png) por cima da tabela de instrumentos. Abre-se a janela de seleção: à esquerda, os instrumentos que o Hydra conhece; à direita, os selecionados para a fonte.

   ![Selecionar instrumentos](../../images/hydra-securities.png)

2. Se o instrumento não aparecer na lista à esquerda, clique em **Baixar**. Desmarque **Todos** e digite **BTCUSDT** em **Código** para solicitar apenas os instrumentos correspondentes.

   ![Baixar instrumentos • Código BTCUSDT](../../images/hydra-securities-choose-all.png)

   Para algumas fontes, em vez da lista completa, é possível [indicar](prepare_for_download/instruments_list.md) os instrumentos necessários.

3. Clique em **OK**. Ao concluir a pesquisa, o Hydra informa quantos instrumentos foram adicionados. O contador mostra a quantidade visível com os filtros atuais e o total. Use o filtro do ByBit para exibir somente os instrumentos obtidos por esta tarefa.

   ![ByBit • Instrumentos](../../images/hydra-security-full-list.png)

4. Digite **BTCUSDT** em **Pesquisa**. O par à vista e um contrato futuro podem ter o mesmo código. Neste exemplo, selecione **BTCUSDT** no mercado **BBIT**, do tipo criptomoeda.

   ![Pesquisa • BTCUSDT / BBIT](../../images/hydra-security-full-list-00.png)

5. Passe o instrumento para a direita com um duplo clique ou com o botão da seta e prima **OK**.

   ![Selecionado • BTCUSDT / BBIT](../../images/hydra-security-full-list-01.png)

## Tipos de dados e período

Na lista de tipos de dados, clique em **Ticks** e **m5**. Assim você recebe tanto os negócios individuais do par quanto as velas de cinco minutos.

![Selecione os tipos de dados • Ticks, m5](../../images/hydra-type-market-data-choose.png)

Para baixar um período fixo, preencha **De** e **Até**. Deixe **Até** em branco para continuar recebendo dados após baixar o histórico. A fonte e a licença precisam oferecer suporte a dados em tempo real. Se a verificação da licença falhar, o Hydra restaurará a data final.

Depois de **OK**, o instrumento aparece na tabela da fonte. A tabela é hierárquica: na linha do instrumento está o seu código e, por baixo, os tipos de dados selecionados com as datas de início e de fim.

![BTCUSDT@BBIT • Ticks, m5](../../images/hydra-choose-market-data.png)

Se para um instrumento não tiver sido selecionado nenhum tipo de dados ou se não tiver definidos o passo de preço, o passo de volume ou o número de casas decimais, aparece o ícone ⚠ à esquerda da sua linha. A dica do ícone explica o que falta.

Selecione a linha do tipo de dado e edite as configurações abaixo da tabela. Você pode aplicar as alterações a várias linhas de uma vez.

- **Tipos de dados**: que dados receber. O conjunto depende da fonte.

  ![Tipos de dados • Velas m5](../../images/hydra-quick-start-02-00.png)

- Abra a lista de velas ao lado dos botões de tipos de dados. Selecione um ou mais períodos. Use **Personalizado** para [definir suas próprias velas](prepare_for_download/custom_candles.md).

  ![Períodos das velas • m5](../../images/hydra-quick-start-02.png)

- Ajuste **De** e **Até**. Por exemplo, selecione apenas **m5** para mudar as datas das velas sem alterar as datas dos ticks.

  Clique em **Configurações** abaixo da tabela. Você pode baixar velas prontas, gerar velas a partir de outros dados ou gerar apenas as que faltam. Para gerar velas, escolha os dados de origem e o campo de preço.

  ![Velas • De, Até, Configurações](../../images/hydra-quick-start-02-01.png)

## Transferência

Para conferir os dados recebidos, escolha um dia inteiro. No exemplo, as duas datas de **m5** são 18 de dezembro de 2026 e os ticks estão desativados. Clique em **Iniciar** e acompanhe o progresso na linha **m5**. O Hydra recebeu do ByBit 288 velas de cinco minutos de BTCUSDT referentes a esse dia. Na barra de status, **C** indica as velas recebidas e **T**, os ticks.

![ByBit • BTCUSDT, m5 • 288 / 288](../../images/hydra-main-start.png)

Também é possível adicionar [outras fontes](data_sources/select_source.md).

Os dados transferidos podem ser [visualizados](working_with_data/view_and_export.md), com eles é possível [construir velas](working_with_data/candles_generation.md) e podem ser [exportados](working_with_data/export_data.md) para vários formatos.

## Por que o contador é maior que o número de velas?

O botão à esquerda habilita a tarefa. A transferência começa quando você clica em **Iniciar**. Se não receber dados, confira as datas e verifique se o tipo de dado está habilitado. O registro na parte inferior da janela mostra os detalhes da conexão.

![Dois pares à vista com velas de cinco minutos na tarefa da fonte](../../images/hydra-source-two-pairs.png)

Em um instrumento, em um dia sem interrupções, há 288 velas de cinco minutos. No exemplo com duas pares, um dia de BTCUSDT já estava armazenado. Na primeira inicialização, chegaram 288 velas de ETHUSDT, seguidas pela última vela de BTCUSDT. O contador mostrou 289 mensagens. Em uma reinicialização subsequente, chegaram apenas as duas velas mais recentes. O conteúdo dos dois arquivos permaneceu inalterado.

Para verificar os resultados, pare a fonte e abra [velas salvas](working_with_data/view_and_export/candles.md). Compara o número de horários únicos abertos separadamente para cada instrumento.

**Ver [tutorial em vídeo](videos/first_start.md)**.
