# Livro de ordens

O componente **Livro de ordens** é uma tabela de ordens limitadas de compra e venda. Na parte superior do componente, deve selecionar a origem de dados a partir da qual os dados serão recebidos. A origem dos dados é o cubo [Painel de livro de ordens](../../strategies/using_visual_designer/elements/market_depths/order_book_panel.md).

Na estratégia, pode utilizar vários tipos diferentes de livros de ordens (ou de diferentes instrumentos) em simultâneo e apresentá-los em diferentes painéis.

![Designer Painel de profundidade de mercado](../../../../images/designer-panel-market-depth.png)

A imagem mostra a fonte `Raw book` num teste histórico com os dados de BTCUSDT. O seletor também disponibiliza o livro agrupado e o livro com os níveis de preço em falta preenchidos para a mesma estratégia.

## Como alinhar o livro de ofertas com uma operação

Confira o código e a praça de negociação. Para uma compra, identifique a melhor oferta de venda anterior ao negócio e o primeiro retrato do livro depois dele. Compare os horários com precisão de milissegundos. O retrato mostra as ordens restantes em cada nível. Confira o volume negociado na [fita de negócios](tick_trades.md) e a execução própria nos [negócios da estratégia](trades.md).

## Conteúdo recomendado

[Posições](positions.md)
