# Registros

O separador **Registros** mostra tudo o que a aplicação comunica sobre o seu funcionamento: mensagens da ligação, das estratégias, da emulação e do próprio Shell.

![Shell registo](../../../images/shell-log-00.png)

Cada entrada é composta pela hora, o nível (depuração, informação, aviso, erro), a origem e o texto. As entradas das estratégias estão marcadas com o identificador da estratégia, pelo que, com várias estratégias a funcionar ao mesmo tempo, se vê de quem é cada mensagem.

Por cima da tabela é apresentado quantos erros e avisos se acumularam, e um botão que limpa o registo. A própria tabela permite filtrar as entradas por nível, pesquisar por texto, escolher as colunas e exportar o conteúdo.

Os registos são o primeiro sítio para onde olhar se uma estratégia não arranca, não regista ordens ou a execução no histórico termina logo depois de começar.

## Como encontrar a causa de uma inversão perdida

Abra o registro após [o teste com limite de volume](emulation.md). Na tabela de ordens, o estado é exibido como **Erro**, mas o contador de erros no registro é zero. O disparador da regra de risco é registrado como aviso.

1. Expandir **Comum → Estratégias** e selecionar o robô desejado. Localize a primeira advertência. Nas mensagens adjacentes, é possível ver quando as operações são bloqueadas e quando a restrição é removida.

![Mensagens da estratégia quando a regra de risco é acionada](../../../images/shell-risk-log-00.png)

2. No campo de busca, digite `StopTrading`. Se as linhas desaparecerem, verifique se **Avisos** estão habilitados. A busca leva em conta os níveis e a fonte selecionados.

![Filtro de avisos por nome da ação](../../../images/shell-log-search-00.png)

3. Volta ao **Comum**, ative **Mensagens** e substitua a consulta por `Started`. Encontre a origem e o momento da transição para o estado ativo. O mesmo texto aparece ao sair deste estado. Leia as duas partes da linha com a seta.

![Busca de mudanças de estado do simulador no registro](../../../images/shell-log-start-00.png)

Limpe a barra de busca antes do próximo início. Se desejar ver as mensagens novas conforme chegarem, ative **Rolagem automática**.

Para investigar a rejeição, abra **Meus negócios**. No teste de referência houve uma venda de uma unidade em 2 de março às 06:45 UTC. A compra seguinte de duas unidades deveria inverter a posição em 3 de março às 06:30 UTC. Quando a regra de volume é acionada, essa compra não é executada. Localize o aviso da estratégia nesse horário. Em uma cópia separada no emulador, remova apenas a regra em teste e repita a execução sem alterar mais nada. Confirme se a compra reapareceu.

## Conteúdo recomendado

[Comum](common.md)
