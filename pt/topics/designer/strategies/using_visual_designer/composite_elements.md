# Elementos compostos

## Quais entradas, saídas e propriedades o autor da estratégia vê?

Abra **Comum → Adicionar → Elementos próprios → Diagrama**. Crie duas ramificações para comparar os valores atuais com os das velas anteriores. Para cada bloco interno, decida independentemente o que será exibido externamente.

1. Em **Configurações avançadas → Comum**, ative **Sockets** para as fontes das duas linhas e para o final **E**. Os conectores de saída externos desses elementos aparecem. O entrada dinâmica pode ter um conector adicional de reserva.
2. Na comparação entre **Agora** e **Antes**, habilite **Parâmetros** para que os operadores possam ser alterados na estratégia. Desative a opção para os valores anteriores dos elementos auxiliares.
3. Salve o elemento e adicione-o à estratégia a partir da paleta. Verifique os nomes dos conectores externos e as propriedades de cada instância.

![Portas e parâmetros visíveis do bloco composto](../../../../images/designer-composite-ports.png)

Ao compor esquemas, existem frequentemente conjuntos de elementos que formam uma funcionalidade completa e que podem ser usados em diferentes esquemas ou várias vezes no mesmo esquema com valores de propriedades diferentes. Esses conjuntos de elementos podem ser colocados num elemento composto separado, que depois será usado como qualquer cubo comum.

Um elemento composto é um esquema normal que é guardado\/carregado\/editado como qualquer esquema de estratégia.

A caixa **Portas** determina quais portas ficam visíveis externamente. **Parâmetros** controla as propriedades disponíveis na instância. Confira as duas opções em cada elemento interno.

Vamos considerar a utilização de elementos compostos no exemplo da estratégia de cruzamento de médias móveis, que ilustra a utilização do elemento composto [Cruzamento](elements/common/crossing.md) várias vezes. A estratégia pode abrir uma posição longa quando a média móvel curta cruza a média móvel longa de baixo para cima, e uma posição curta quando a média móvel curta cruza a média móvel longa de cima para baixo. O esquema da parte da estratégia de cruzamento de médias móveis onde é determinado o momento do cruzamento das médias móveis é apresentado na figura abaixo:

![Designer Criação de elementos compostos 00](../../../../images/designer-creating-composite-elements-00.png)

Como o cruzamento de médias móveis difere apenas na sua possível direção (a curta cruza de cima para baixo ou de baixo para cima), a parte do esquema que determina o momento do cruzamento pode ser extraída para um elemento composto separado. Quando adiciona este elemento ao esquema, especifica as propriedades que definem o algoritmo de cruzamento das médias móveis. O esquema do elemento composto pelo qual o cruzamento é determinado é apresentado na figura abaixo:

![Designer cruzamento 01](../../../../images/designer-crossing-01.png)

O diagrama do elemento composto é constituído por elementos simples e baseia-se na memorização dos valores atuais (Prev In 1 e Prev In 2) e na comparação entre pares de valores atuais (CurrComparison) e anteriores (PrevComparison). Como cada um dos valores de entrada é usado em dois elementos do diagrama, os elementos de [Combinação](elements/common/combination.md) (In 1, In 2) são colocados na entrada do elemento composto, permitindo dividir uma entrada em dois elementos e passar o valor de entrada para os elementos [Comparação](elements/common/comparison.md) e [Valor anterior](elements/common/prev_value.md). Quando chega um novo valor à entrada, os valores atuais são comparados e um novo valor é passado para o elemento [Valor anterior](elements/common/prev_value.md), a partir do qual é passado o valor anterior da entrada atual; em seguida, os valores anteriores são comparados. Se ambas as condições forem cumpridas, o que é verificado usando a [Condição lógica](elements/common/logical_condition.md) And, então o valor do sinalizador ativado é passado para a saída do elemento composto, podendo ser usado como disparador de uma ação posterior.

Para os cubos CurrComparison e PrevComparison, a opção **Parâmetros** do grupo de propriedades **Geral** está definida. Por isso, as propriedades destes cubos foram incluídas nas propriedades do elemento composto [Cruzamento](elements/common/crossing.md), que serão posteriormente especificadas ao usar um elemento composto no esquema da estratégia.

![Designer cruzamento 00](../../../../images/designer-crossing-00.png)

## Atualizar um modelo e manter as configurações no diagrama

Adicione duas instâncias. Para a primeira, altere **Agora** de `>=` para `>`. Verifique o elemento original e a segunda instância. Em seguida, defina **Agora** como `>` e **Antes** como `<=` no modelo. Adicione uma terceira instância a partir da paleta para ver seus valores iniciais.

Instâncias existentes podem armazenar suas configurações. Verifique os operadores para cada uma, remova o bloco de demonstração e [exporte o diagrama com dependências](../../export_import/export.md). Importar em um perfil separado mostrará se um único arquivo é suficiente para a transferência.

![Comparar dois valores em velas consecutivas](../../../../images/designer-composite-instance.png)

## Conteúdo recomendado

[Apresentar velas no gráfico](schema_samples/display_candles_on_chart.md)
