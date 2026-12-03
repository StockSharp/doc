# Obter o melhor preço para o instrumento

Este esquema lê o melhor preço de compra do instrumento selecionado.

![Designer Obter as melhores cotações para a ferramenta 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

O cubo [Livro de ofertas](../elements/market_depths/order_book.md) recebe atualizações do instrumento escolhido na estratégia quando a entrada do instrumento fica desconectada. Ligue sua saída a um [Conversor](../elements/converters/converter.md).

Defina o tipo como **Livro de ofertas**. Abra **Propriedade**, digite `BestBid.Price` e clique em **Aplicar**. Cada atualização com ofertas de compra fornece o melhor preço de compra.

## Conteúdo recomendado

[Obter posição atual](get_current_position.md)
