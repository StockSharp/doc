# Linhas

A estratégia no designer é um esquema de um conjunto de elementos e ligações entre eles. Cada ligação vai do parâmetro de saída de um cubo para o parâmetro de entrada de outro cubo. Normalmente, todas as linhas de ligação são coloridas a cinzento, mas quando aponta para o cubo ao qual pertencem, as linhas ficam pretas.

![Captura de ecrã de Linhas](../../../../images/designer-line-00.png)

Cada ligação pode ser realçada apontando para ela e clicando com o botão esquerdo do rato. A ligação selecionada será marcada com círculos nas extremidades da linha; ao agarrá-los, pode redireccionar a linha. Se premir a tecla Del na linha selecionada, esta será eliminada.

Pode ligar entre si parâmetros das mesmas cores (os mesmos tipos de dados), excepto os seguintes tipos de parâmetros:

- O parâmetro **preto** pode aceitar quaisquer dados. Na maioria das vezes, estes parâmetros são utilizados para passar sinais para quaisquer ações dentro do elemento. Por exemplo, o elemento [Variável](elements/data_sources/variable.md) armazena um valor e, quando recebe um sinal, passa o valor para a saída.
- O parâmetro **verde** pode aceitar diferentes tipos de dados comparados. Por exemplo, valores numéricos, valores de indicadores, cadeias de caracteres, etc.

## Como substituir a origem de uma ramificação

Certifique-se de que consegue ver as duas extremidades da linha selecionada. Mova sua extremidade para um conector compatível na segunda fonte. Verifique o início da linha em outro indicador—ele deve permanecer no origem inicial. Para verificar a remoção, selecione uma linha e apague-a, depois restaure a conexão. As interseções de linhas no canvas não criam um conector compartilhado.

![Duas conexões de uma fonte para indicadores diferentes](../../../../images/designer-independent-links.png)

## Conteúdo recomendado

[Modelo de eventos](event_model.md)
