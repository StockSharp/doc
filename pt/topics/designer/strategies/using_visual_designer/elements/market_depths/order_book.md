# Livro de ordens

![Designer Livro de ordens 00](../../../../../../images/designer-order-book-00.png)

O cubo é usado para obter o livro de ordens pelo instrumento especificado.

### Conectores de entrada

- **Instrumento** - o instrumento para o qual é necessário obter um livro de ordens.

### Conectores de saída

- **Livro de ordens** - alterações do livro de ordens a partir do momento em que subscreve a receção dos dados (a entrada do instrumento na entrada do elemento).

## Do fonte para tabela

Verifique se o armazenamento contém retratos de livro de ofertas. Conecte a saída ao input do [Panorama de Livro de Ofertas](order_book_panel.md) e adicione o componente **Livro de ofertas** antes do início. Selecione o painel criado como fonte. No ponto de interrupção, antes da segunda retrato ser transferida, a tabela pode ainda exibir a primeira. Compare os dados pelo tempo.

![Fonte do livro de ofertas conectada ao instrumento](../../../../../../images/designer-depth-view.png)

## Conteúdo recomendado

[Livro de ordens agrupado](grouped_order_book.md)
