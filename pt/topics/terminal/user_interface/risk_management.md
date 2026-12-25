# Gestão de risco

No painel **Risco**, pode definir as definições de controlo de risco. O painel abre-se com a opção **Vista → Riscos** do [menu principal](ribbon.md).

Para adicionar uma **Regra de risco**, é preciso selecionar o seu tipo na lista por baixo da tabela e premir o botão **Adicionar regra**. A regra aparece na tabela e, à direita, as suas definições: a condição de acionamento da **Regra de risco** e a ação (Fechar posições, Parar negociação, Cancelar ordens) que será executada quando a condição se verificar. Por baixo das definições é apresentada a descrição da regra selecionada. O botão **Excluir regra** elimina as regras selecionadas.

![Terminal Regra de risco](../../../images/terminal-risk-rule.png)

As regras são verificadas pela ligação do Terminal, sobre as ordens, os negócios e os dados de carteira que passam por ela. O conjunto de regras é guardado entre arranques do programa.

A lista de regras de risco e a respetiva descrição está disponível na secção [Gestão de risco](../../designer/user_interface/risk_management.md).

## Testar a threshhold de um limite de volume

Selecione **Volume da ordem**, defina-o para 2, e escolha a ação **Parar de negociar**. Para reprodução, utilize um emulador isolado. No teste de controle, um receptor local de mensagem foi colocado atrás do adaptador de risco. As ordens não foram enviadas à bolsa.

![Volume de duas unidades e ação para interromper as operações](../../../images/terminal-risk-order-volume.png)

| Solicitação | Volume | O que aconteceu no teste histórico |
| ---: | ---: | --- |
| 1 | 1,99 | A ordem passou pela verificação |
| 2 | 2,00 | A regra foi ativada e o adaptador rejeitou esta ordem |
| 3 | 2,01 | A ordem foi rejeitada enquanto o bloco estava ativo |
| 4 | 1,99 | A regra levantou o bloco e a ordem passou pela verificação |
| 5 | 2,01 | A regra foi ativada novamente e o adaptador rejeitou a ordem |

**O limite faz parte da condição.** Neste exemplo, apenas as solicitações 1 e 4 chegaram ao destinatário. Com limite de 2, o adaptador rejeita tanto as novas ordens quanto as alterações com volume especificado de duas unidades ou mais. Ainda é possível cancelar ordens. Um limite de zero desativa essa regra.

O bloco é levantado na próxima ordem válida, se a negociação não for restrita por outra regra. Para verificar sua build, compare as mensagens no [registro](logs.md) com as respostas pelo número da solicitação. Em builds antigas, a primeira ordem que causou uma parada pode ter passado. Verifique tanto o primeiro disparo na solicitação 2 quanto o re-disparo na solicitação 5.
