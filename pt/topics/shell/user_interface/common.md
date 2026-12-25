# Comum

O separador **Comum** mostra o que chegou através da ligação: carteiras, posições, ordens, negócios próprios e instrumentos.

![Shell comum 00](../../../images/shell-common-00.png)

A área é composta por painéis independentes. Qualquer um deles pode ser arrastado pelo título para outro sítio, dividir a área na vertical ou na horizontal, desacoplar o painel numa janela à parte e voltar a acoplá-lo. A disposição é guardada com o botão **Salvar layout** da barra de comandos e restaurada no arranque seguinte.

| Painel | O que mostra |
|---|---|
| **Posições** | portfólios e posições por elas |
| **Ordens** | as ordens e as recusas de registo |
| **Meus negócios** | os negócios próprios |
| **Instrumentos** | instrumentos selecionados e suas cotações |

Enquanto a ligação não estiver estabelecida, os painéis ficam vazios, e na barra de estado na parte inferior da janela é apresentada uma dica de que é preciso ligar-se.

À direita da barra de comandos é apresentado quantos instrumentos, carteiras, ordens e negócios existem agora na área.

## Monitore dois contratos de futuros

Após [conectar-se à Binance Futures Demo](../connections_settings.md) o diretório de instrumentos já contém os contratos disponíveis. A lista de observações pode estar vazia nesse momento.

1. Abra **Instrumentos** e clique em **+**. No campo acima da tabela marcado **Em armazenamento**, digite `BTCUSDT`.
2. Selecione a linha com o código exato `BTCUSDT` e bolsa `BNBFT`. Na lista, podem haver contratos com uma data no nome. Use a seta direita para mover os futuros selecionados para a lista **Ativado**.
3. Substitua a consulta de busca por `ETHUSDT`, adicione um segundo contrato e clique em **OK**. Ambas as linhas deverão permanecer na tabela.

![Dois contratos futuros na lista de seleção](../../../images/shell-watch-pair-00.png)

Após receber as cotações, compare os preços das últimas operações. Clique em cada linha para visualizar, à direita, o tamanho do tick, o passo de volume e o volume mínimo. As cotações podem aparecer em momentos diferentes.

![Cotações de dois contratos e parâmetros de ETHUSDT](../../../images/shell-watch-prices-00.png)

Para remover um contrato, selecione-o na lista da direita e clique na seta para a esquerda. **Cancelar** mantém o conjunto original, **OK** salva a alteração.

## Como verificar operações

Encontre a ordem em **Ordens** e verifique seu número, status e quantidade restante. Para este número de ordem em **Meus negócios**, é possível localizar uma ou várias execuções. Em **Posições**, verifique a quantidade final para o portfólio e instrumento desejado. Uma mudança de preço na tabela **Instrumentos** não significa necessariamente que uma operação tenha ocorrido na conta.

### Duas operações em um milisegundo

No demo, a posição antes da venda era 0,003. Uma ordem única de 0,006 gerou duas execuções às 06:52:39,565 UTC. A primeira executou 0,0012 no preço de 47 200 e a segunda executou 0,0048 no preço de 47 198,30. As duas linhas possuem IDs de negociação diferentes e o mesmo ID de ordem.

Some o volume de execução e verifique a posição após cada execução. A primeira deixa uma posição de 0,0018 e a segunda a leva para −0,003. Manter apenas uma linha por timestamp resulta em volumes e totais de posição incorretos. Ao verificar o saldo, inclua a comissão em cada execução.

## Conteúdo recomendado

[Tempo real](real_time.md)

[Registros](log.md)
