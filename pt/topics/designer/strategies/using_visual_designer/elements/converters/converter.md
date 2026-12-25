# Conversor

![Captura de ecrã de Conversor](../../../../../../images/designer-converter-00.png)

O cubo é usado para converter objetos complexos em tipos de dados simples. Por exemplo, permite obter o valor do passo de preço do instrumento.

### Conectores de entrada

- **Quaisquer dados** - um determinado tipo de objetos complexos que são recebidos.

### Conectores de saída

- **Quaisquer dados** - o valor da propriedade selecionada para o objeto recebido.

### Parâmetros

- **Tipo de dados** - o tipo de dados a introduzir. O tipo do parâmetro de entrada depende do valor selecionado.
- **Propriedade** - a árvore de propriedades do tipo selecionado, que pode ser obtida na saída do cubo. O conjunto de propriedades disponíveis depende do tipo de dados selecionado e aparece apenas depois de selecionar o tipo de dados necessário.

## Arredonde o preço para o tamanho do tick do instrumento

O conversor extrai o preço de negociação e o passo do instrumento. Se o passo for 0,01, o preço 305,235 encontra-se entre dois níveis aceitáveis. Para fins práticos, arredonde a compra para baixo para 305,23 e a venda para cima para 305,24. Primeiro, divida o valor pelo passo, arredonde na direção desejada e multiplique de volta. O número de dígitos exibidos afeta apenas a aparência do número.

![Arredondamento do preço de venda para cima até o próximo incremento válido](../../../../../../images/designer-price-step.png)
