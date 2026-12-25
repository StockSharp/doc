# Criar um cubo e um indicador

O algoritmo para criar um cubo ou indicador a partir de um assembly DLL é semelhante ao processo a partir de código (ver a criação de um [cubo](../using_code/csharp/creating_your_own_cube.md) e de um [indicador](../using_code/csharp/create_own_indicator.md)), exceto na etapa de seleção de conteúdo. De forma semelhante, ao adicionar uma [estratégia a partir de DLL](../using_dll.md), pode escolher tanto o tipo de cubo como o tipo de indicador, se estes tiverem sido criados na DLL ligada:

![Criar um cubo e um indicador 00 (1)](../../../../images/designer-import-element-00.png)

Para o exemplo de indicador, adicione a assembly `StockSharp.Algo.Indicators.dll`. A classe base para indicadores é [BaseIndicator](xref:StockSharp.Algo.Indicators.BaseIndicator).

![Criar um cubo e um indicador 00 (2)](../../../../images/designer-import-indicator-00.png)

Ao criar um cubo, inclua o pacote NuGet [StockSharp.Diagram.Core](https://www.nuget.org/packages/stockSharp.diagram.core) para compilar o código. Ele contém a classe base para todos os cubos: [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement).

Ao adicionar cubos ou indicadores ligados ao diagrama, tem de seguir os passos descritos nas secções de [cubo](../using_code/csharp/creating_your_own_cube.md) ou [indicador](../using_code/csharp/create_own_indicator.md).

## Um assembly com dois tipos

A biblioteca de exemplos `ChartTools.dll` contém o elemento personalizado `CandleSplit` e o indicador `CloseSpan`. Ao adicionar um **Elemento personalizado**, selecione o primeiro tipo. Ao adicionar um **Indicador**, especifique o mesmo DLL e selecione o segundo tipo. A lista mostra os tipos apropriados ao item que está sendo adicionado.

Na paleta, procure por um elemento pelo nome de uma configuração salva, por exemplo `ChartTools`. No **Indicador**, localize a propriedade `CloseSpan` sob **Tipo**. Aplique a mesma vela aos dois cenários. No tutorial, o corpo da terceira vela é igual a 0,02. Quando o limite é 0,2, ativa-se a ramificação para valores pequenos. Quando o limite é 0,02, ativa-se a ramificação para valores grandes. A amplitude dos três preços de fechamento é de 0,10 em ambos os casos.

![Limite do bloco personalizado da biblioteca nos parâmetros do esquema](../../../../images/designer-library-block.png)

## Ver Também

[Depurar uma DLL com o Visual Studio](debug_dll_in_visual_studio.md)
