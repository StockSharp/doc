# Obter nível de preço do livro de ordens

Este esquema lê o preço do quinto nível de compra.

![Designer modelo de eventos 00](../../../../../images/designer-event-model-00.png)

Ligue a saída do [Livro de ofertas](../elements/market_depths/order_book.md) a um [Conversor](../elements/converters/converter.md) do tipo **Livro de ofertas**.

Abra **Propriedade**, digite `Bids[4].Price` e clique em **Aplicar**. Os índices começam em 0, então o índice 4 seleciona o quinto nível de compra. Para obter seu volume, use `Bids[4].Volume`. Quando esse nível estiver ausente, o conversor não emite valor.

## Conteúdo recomendado

[Galeria](../../../strategy_gallery.md)
