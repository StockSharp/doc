# Modificar posição

![Designer Modificar posição 00](../../../../../../images/designer-position-modify-00.png)

O componente "Modificar posição" é utilizado para alterar uma posição de negociação com base em condições especificadas.

## Conectores de entrada

- **Instrumento**: O instrumento cuja posição será modificada.
- **Acionador**: Sinal para ativar a modificação da posição.
- **Carteira**: A carteira no âmbito da qual a operação ocorre.
- **Volume** é obrigatório para operações sem condições, abertura, aumento e diminuição de posições. Para fechamento e reversão, o volume é determinado com base na posição atual.
- **Último preço** e **Último volume**: Para os algoritmos "VWAP" e "Iceberg", são necessários dados sobre o último preço e o último volume da transação.
- **Cancelar**: Sinal para cancelar a configuração da posição, por exemplo, devido a um tempo limite.

## Conectores de saída

- **Ordem**: Informação sobre a ordem colocada.
- **Transação**: Informação sobre a transação realizada na ordem.
- **Saldo**: Este conector transmite informação sobre a parte da posição que não foi realizada no fim da operação de modificação da posição. O valor devolvido pelo conector indica o resultado da operação:
  - `0` significa que o componente concluiu com êxito a operação de modificação da posição e que todas as ações planeadas foram executadas.
  - `-1` indica que o componente não iniciou a modificação da posição devido a uma incompatibilidade entre a posição atual e a condição especificada (por exemplo, se a posição atual for diferente de zero e a condição for "Abrir posição").
  - Qualquer valor superior a `0` assinala que o processo de modificação da posição foi interrompido antes da conclusão. Isto pode acontecer devido a cancelamento através da lógica do esquema ou a um erro durante o registo da ordem.

## Parâmetros

- **Condição**: Condições de modificação da posição:
  - **Nenhum** — uma ordem de volume especificado na direção especificada, incluindo quando a posição for não nula.
  - **Abertura de posição** — entrada do volume especificado quando a posição for zero.
  - `Fechar posição`: Fecha a posição atual.
  - `Reduzir`: Reduz o tamanho da posição atual.
  - `Aumentar`: Aumenta o tamanho da posição atual.
  - `Inverter`: Coloca uma ordem com o dobro do volume absoluto da posição atual para obter uma posição de sinal oposto após a execução completa.
- **Direção**: Especifica a direção para "Abrir posição" e "Nenhuma", e serve como filtro opcional para outras condições.
- **Algoritmo**: As opções incluem "Ordem de mercado", "VWAP", "Iceberg".
- **Parte**: A fracção do volume total que será dividida em segmentos mais pequenos ao utilizar algoritmos como "VWAP" ou "Iceberg".

Se o componente receber um sinal de acionamento quando já iniciou a alteração do volume, ignora o novo sinal de acionamento. Se as condições de modificação forem incompatíveis com o estado atual da posição (por exemplo, tentar "Abrir posição" quando já existe uma posição aberta), o componente devolve imediatamente `-1` através do conector de saída **Saldo**, indicando que a operação não é necessária e não foi iniciada.

## Nota

Para gestão de ordens de baixo nível, pode ser utilizado o componente [Registo de ordem](../orders/register.md). Para uma gestão de posições de nível superior, recomenda-se este componente "Modificar posição".

## Verifique a posição resultante

Escolha compra, execução de mercado e **Abertura de posição**. Conecte o sinal de cruzamento ao disparador e uma variável com valor 1 à entrada de volume. Se você deixar os inputs de instrumento e portfólio sem conexão, o bloco utilizará as configurações da estratégia.

Com uma posição inicial de zero, realize uma compra no **Negócios**. Verifique a saída **Saldo**. Um valor zero indica que todo o volume necessário foi processado. Após a abertura, um sinal subsequente com a mesma condição retorna −1. O comando não gera uma segunda ordem.

![Sinal de compra conectado ao bloco de posição](../../../../../../images/designer-position-fill.png)

## Ver também

- [Registo de ordem](../orders/register.md)
