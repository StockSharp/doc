# Preços de exercício

![Captura de ecrã de Preços de exercício](../../../../../../images/designer-derivatives-00.png)

O cubo é usado para obter uma lista de opções por um filtro especificado.

### Conectores de entrada

- **Instrumento** - o instrumento, o ativo subjacente.

### Conectores de saída

- **Opções** - a lista de opções pelo ativo subjacente.

### Parâmetros

- **Tipo de opção** - o tipo de opção pode ser opção de compra (call) ou opção de venda (put).
- **Data de vencimento** - a data de vencimento da opção.
- **Preço de exercício (←)** — número de passos abaixo do strike central. Um campo vazio deixa esse lado sem restrição.
- **Preço de exercício (→)** — número de passos acima do strike central. Em um passo de 500, um deslocamento de três passos corresponde a 1 500 pontos.

## Selecione duas opções com o mesmo strike

Especifique o ativo subjacente, a data de vencimento e o tipo **Call** ou **Put**. Os deslocamentos para a esquerda e para a direita são definidos pelo número de etapas ao longo dos preços de exercício disponíveis. Para verificar, defina ambos os limites para zero, em seguida, compare com o intervalo composto por uma etapa para a esquerda e duas etapas para a direita.

No conjunto de amostras `RIM5@FORTS` com data de vencimento 19 de junho de 2025 e sem seleção por tipo, a strike central 110 000 gera dois contratos. Se apenas um contrato chegar, verifique o tipo e a presença de ambas as entradas na lista de referência.

![Tipo de opção, vencimento e intervalo de preços de exercício](../../../../../../images/designer-strike-filter.png)

## Conteúdo recomendado

[Cruzamento](../common/crossing.md)
