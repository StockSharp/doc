# Livro de ordens agrupado

![Designer Livro de ordens agrupado 01](../../../../../../images/designer-grouped-order-book-01.png)

![Designer Livro de ordens agrupado 00](../../../../../../images/designer-grouped-order-book-00.png)

O cubo agrupa os níveis de preço de cada lado do livro de ordens e soma os seus volumes. No exemplo, o intervalo de preços é 3. Os volumes de compra 1 a 100 e 2 a 99 aparecem juntos como volume 3 a 100.

### Conectores de entrada

- **Livro de ordens** - o livro de ordens a agrupar.

### Conectores de saída

- **Livro de ordens** - o livro de ordens agrupado.

### Parâmetros

- **Intervalo de preços** - o intervalo de preços em que as ordens serão agrupadas.

## Verifique a soma dos volumes

Defina a faixa para 0,02 e compare o primeiro retrato com o livro de ofertas original. Some os volumes dos níveis originais que entram no primeiro grupo e verifique o preço na fronteira do próximo grupo. Repita no outro lado e altere a faixa para 0,03.

Com um retrato completo não alterado, a soma em cada lado é preservada. No final do registro de controle para `SBER@MICEX`, isso corresponde a 13 031 no lado de compra e 17 386 no lado de venda. Não compare as somas após restrição adicional de profundidade.

![Agrupamento de ordens por preço no livro](../../../../../../images/designer-grouped-depth.png)

## Conteúdo recomendado

[Livro de ordens esparso](sparse_order_book.md)
