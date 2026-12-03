# Obter posição atual

Este esquema calcula o volume da ordem para inverter uma posição.

![Designer Determinação da posição de volume 00](../../../../../images/designer-determination-of-volume-position-00.png)

O cubo [Posição](../elements/positions/current.md) lê a posição do instrumento e da carteira escolhidos na estratégia quando as duas entradas ficam desconectadas. Ligue a saída à entrada `pos` dos dois cubos **Fórmula**.

Use `pos + 1` com a **Validação** `pos == 0`. Esse ramo fornece o volume inicial 1 quando a posição está zerada. Use `abs(pos) * 2` com a **Validação** `pos != 0` para calcular o volume necessário para inverter uma posição aberta.

Ligue as duas saídas a **Combinação** com o tipo **Valor numérico**. Apenas o ramo que satisfaz a validação emite um valor.

## Conteúdo recomendado

[Obter nível de preço do livro de ordens](get_order_book_price_level.md)
