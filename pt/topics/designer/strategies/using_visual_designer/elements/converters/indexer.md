# Indexador

> [!NOTE]
> Esta página descreve um bloco de versões anteriores do Designer, omitido da paleta atual.

O elemento é usado para obter um elemento de uma coleção com o índice especificado.

### Conectores de entrada

- **Quaisquer dados** - a coleção de elementos.

### Conectores de saída

- **Quaisquer dados** - o elemento da coleção com o índice especificado nos parâmetros.

### Parâmetros

- **Índice** - o índice do elemento pretendido.

## Como obter um nível em um novo diagrama

Para ler o nível de profundidade do mercado, use o [Conversor](converter.md) com tipo **Livro de ofertas**. No campo **Propriedade**, defina `Bids[2].Price` e clique em **Aplicar**. Trata-se do terceiro preço de compra. Para o volume no mesmo nível, especifique `Bids[2].Volume`. Caso haja menos de três níveis, não haverá evento de saída. Este método é adequado para [seleção de nível](../../schema_samples/get_order_book_price_level.md), mas não substitui o acesso arbitrário a qualquer coleção.

![Preço do terceiro nível de compra no livro de ofertas](../../../../../../images/designer-depth-property.png)

## Conteúdo recomendado

[Conversor](converter.md)
