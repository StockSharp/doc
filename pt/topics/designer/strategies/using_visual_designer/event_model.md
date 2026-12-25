# Modelo de eventos

A abordagem de criação de esquemas no [Designer](../../../designer.md) baseia-se na geração e posterior processamento de eventos. Ao construir uma estratégia, não se sabe quando ocorrerá um evento de alteração dos dados de mercado, mas é possível subscrever esse evento e processá-lo em conformidade.

Cada cubo do [Designer](../../../designer.md) que tenha um parâmetro de saída é o gerador do evento. E os cubos que têm um parâmetro de entrada podem subscrever o evento gerado pelo parâmetro de saída. Subscrever um evento não é mais do que criar uma linha de ligação entre dois cubos.

No exemplo, o cubo [Livro de ofertas](elements/market_depths/order_book.md) envia cada atualização ao [Conversor](elements/converters/converter.md) conectado. O conversor lê `Bids[4].Price` e encaminha o preço do quinto nível de compra aos cubos ligados à sua saída.

![Designer modelo de eventos 00](../../../../images/designer-event-model-00.png)

## Dois eventos em uma vela

Ligue **Velas** à SMA 3 e à SMA 7. Quando as duas médias estiverem prontas, uma única atualização da vela pode acionar o bloco [Combinação](elements/common/combination.md) duas vezes. Coloque um ponto de interrupção na saída. Em cada pausa, registre o horário da vela de origem e o resultado. Duas chamadas com o mesmo horário não significam que chegaram duas velas.

![Dois ramos de médias móveis reunidos em uma saída](../../../../images/designer-branch-events.png)

## Conteúdo recomendado

[Primeira estratégia](first_strategy.md)
