# Livro de ordens esparso

![Designer Livro de ordens esparso 01](../../../../../../images/designer-sparse-order-book-01.png)

![Designer Livro de ordens esparso 00](../../../../../../images/designer-sparse-order-book-00.png)

O cubo preenche as lacunas nos dois lados do livro de ordens e entre os melhores preços de compra e de venda. Os níveis inseridos têm volume zero. Com um passo de 1, a imagem mostra níveis acrescentados a 98 e 101.

### Conectores de entrada

- Livro de ordens – o livro de ordens original.

### Conectores de saída

- Livro de ordens – o livro de ordens com os níveis em falta preenchidos.

### Parâmetros

- **Intervalo de preços** – o passo entre os níveis inseridos, em unidades de preço.

## Distinguir um nível de preço vazio de uma ordem

Compare o mesmo retrato a intervalos de 0,01 e 0,02. As linhas adicionadas possuem volume nulo. Para ler os preços melhores reais nesse tipo de tabela, localize o primeiro volume não nulo em cada lado. Para o cálculo da spreads com base nas ordens originais, utilize o livro de ofertas antes de inserir níveis vazios.

![Intervalo para preencher níveis de preço ausentes](../../../../../../images/designer-sparse-depth.png)

## Conteúdo recomendado

[Livro de IV](../options/iv_book.md)

[Livro de ordens truncado](truncated_order_book.md)
