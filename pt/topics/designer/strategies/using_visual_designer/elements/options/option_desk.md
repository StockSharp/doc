# Mesa de opções

![Designer painel de opções 00](../../../../../../images/designer-options-board-00.png)

O cubo é usado para apresentar o painel de opções.

Para apresentar o **Mesa de opções**, é necessário adicionar o componente gráfico **Mesa de opções**.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).

![Designer painel de opções 01](../../../../../../images/designer-options-board-01.png)

![Designer painel de opções 02](../../../../../../images/designer-options-board-02.png)

## Cadeia de opções para uma única strike

Passe as [opções](strikes.md) selecionadas para o carrinho e conecte a placa. Antes do início, adicione o componente gráfico correspondente. Após receber a lista, a própria placa solicita os dados para seus instrumentos.

Para um mesmo preço de exercício, calcule o spread da opção de compra e da opção de venda separadamente. Subtraia o preço de compra do preço de venda. No exemplo, os resultados são 380 e 320, respectivamente. Limite a lista de entrada às opções de compra e confira se o lado das opções de venda fica vazio.

![Cotações de opções de compra e venda na cadeia de opções](../../../../../../images/designer-option-desk.png)

## Conteúdo recomendado

[Gráfico de posições](chart_positions.md)
