# Obter o melhor preço para o instrumento

Este esquema lê o melhor preço de compra do instrumento selecionado.

![Designer Obter as melhores cotações para a ferramenta 00](../../../../../images/designer-get-best-quote-for-instrument-00.png)

O cubo [Livro de ofertas](../elements/market_depths/order_book.md) recebe atualizações do instrumento escolhido na estratégia quando a entrada do instrumento fica desconectada. Ligue sua saída a um [Conversor](../elements/converters/converter.md).

Defina o tipo como **Livro de ofertas**. Abra **Propriedade**, digite `BestBid.Price` e clique em **Aplicar**. Cada atualização com ofertas de compra fornece o melhor preço de compra.

## Par de dados incompleto e tempo limite

Reproduza uma gravação em que a primeira oferta de venda chegue sem uma oferta de compra. Defina o [tempo limite de sincronização](../elements/common/sync.md) como um segundo. No exemplo, a próxima atualização chega após 23 segundos e não deve completar o par expirado. Os próximos preços válidos são 305,26 e 305,22, com spread de 0,04.

## Conteúdo recomendado

[Obter posição atual](get_current_position.md)
