# Substituir uma ordem

![Designer Mover aplicativos 00](../../../../../../images/designer-moving-applications-00.png)

Este bloco é utilizado para modificar uma ordem de um instrumento.

### Conectores de entrada

- **Acionador** - o sinal que determina quando deslocar uma ordem.
- **Ordem** - a ordem que será modificada.
- **Preço** - valor numérico do novo preço.
- **Volume** - valor numérico do novo volume.

### Conectores de saída

- **Ordem** - a ordem modificada, que pode ser utilizada para obter transações correspondentes através do elemento **Transações por ordem** e para apresentação no gráfico através do bloco **Painel do gráfico**.
- **Erro** - um erro ao deslocar a ordem.
- **Negócio** - a negociação da ordem colocada.

Parâmetros

- **Preço zero** - um preço zero regista uma ordem de mercado.

## Mude o preço e a quantidade restante

Na paleta encontre **Substituição de ordem**. Envie a ordem ativa original e um novo preço. Primeiro, pause antes de enviar e verifique a quantidade restante. Após receber a resposta, compare o estado da ordem antiga com os parâmetros da nova ordem. Se a ordem original já foi totalmente executada antes da recepção do comando, não há ação adicional a ser tomada.

Em um cenário separado, defina um novo volume de 2 e um preço de 330. Verifique o número da ordem e o preço real da sua própria operação. O suporte para alteração de uma transação depende da conexão e da seção.

![Ordem original e novo preço limite no diagrama](../../../../../../images/designer-replace-order.png)

## Ver também

[Cancelar ordem](cancel.md)
