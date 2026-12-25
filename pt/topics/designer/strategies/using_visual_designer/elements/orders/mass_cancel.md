# Cancelamento em massa de ordens

![Captura de ecrã de Cancelamento em massa de ordens](../../../../../../images/designer-mass-cancellations-00.png)

Este bloco é usado para cancelar todas as ordens de um instrumento.

### Conectores de entrada

- **Acionador** - o sinal que determina o momento em que é necessário cancelar ordens.
- **Carteira** - a carteira para a qual todas as ordens têm de ser canceladas.
- **Instrumento** - o instrumento para o qual todas as ordens têm de ser canceladas.

### Conectores de saída

- **Resultado** - um sinalizador que sinaliza o sucesso da operação.

### Parâmetros

- **Direção** - a direção das ordens a cancelar (compra ou venda), atua como sinal de cancelamento para a ordem.

## Verificar filtração por lado da ordem

Crie ordens de compra e venda ativas a partir de uma estratégia no emulador. Selecione apenas ordens de compra. Até que a estratégia pare, compare os estados das duas linhas. A ordem de venda deve permanecer ativa. Verifique suas ordens nos instrumentos e no portfólio selecionados.

Repita o pedido de cancelamento das ordens de venda com duas ordens de compra ativas. A resposta pode indicar sucesso mesmo sem ordens correspondentes. Compare a tabela antes e depois para saber quantas ordens foram canceladas. Se o cancelamento for recusado, a resposta será negativa.

![Filtro por lado antes de cancelar um grupo de ordens](../../../../../../images/designer-cancel-side.png)

## Ver também

[Registo de ordem](register.md)
