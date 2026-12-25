# Cancelamento de ordem

![Captura de ecrã de Cancelamento de ordem](../../../../../../images/designer-cancellations-00.png)

Este bloco é usado para cancelar uma ordem de um instrumento.

### Conectores de entrada

- **Acionador** - o evento que aciona o cancelamento da ordem.
- **Ordem** - o sinal usado para determinar o momento em que uma ordem tem de ser cancelada.

### Conectores de saída

- **Ordem** - a ordem cancelada, que pode ser usada para obter transações para ela usando o elemento **Transações**, bem como para a apresentar no gráfico usando o bloco **Painel do gráfico**.
- **Erro** - um erro no cancelamento da ordem (por exemplo, a ordem já foi executada ou cancelada anteriormente).

## Como cancelar apenas uma das duas ordens

Na entrada **Ordem** passe um objeto proveniente da saída da primeira [registo](register.md), e no disparador — o evento de cancelamento. Durante a pausa, compare os números de sequência, preços e quantidades restantes das duas ordens. Repita com a segunda registo. Para ordens já inativas, não é enviada uma nova solicitação de cancelamento. Neste caso, não aguarde a confirmação de cancelamento da segunda parte.

![Cancelamento de uma ordem pela conexão com o bloco de registro](../../../../../../images/designer-cancel-one.png)

## Ver também

[Cancelamento em massa de ordens](mass_cancel.md)
