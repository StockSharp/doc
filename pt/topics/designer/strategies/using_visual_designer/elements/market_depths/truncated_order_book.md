# Livro de ordens truncado

![Captura de ecrã de Livro de ordens truncado](../../../../../../images/designer-marketdepthtruncatediagramelement-00.png)

O cubo é usado para obter um livro de ordens truncado até uma profundidade especificada.

### Conectores de entrada

- **Livro de ordens** é um livro de ordens que tem de ser truncado.

### Conectores de saída

- **Livro de ordens** é o livro de ordens truncado.

### Parâmetros

- **Profundidade** - a profundidade máxima do livro de ordens.

## Verifique o limite de profundidade do livro de ofertas

Deixe três níveis em cada lado e passe o resultado para o [Conversor](../converters/converter.md). Para uma ordem de compra, especifique `Bids[2].Price`. No exemplo do primeiro screenshot, o preço é 305,21. Selecionar `Bids[4].Price` não gerará um sinal porque o quinto nível foi excluído. Da mesma forma, verifique `Asks[2].Price` no lado de venda.

![Limite de níveis do livro de ofertas](../../../../../../images/designer-depth-limit.png)

## Conteúdo recomendado

[Livro de IV](../options/iv_book.md)
