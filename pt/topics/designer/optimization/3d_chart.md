# Relatório tridimensional

Os resultados da otimização podem ser visualizados como um gráfico 3D. Para isso, no painel de resultados, tem de mudar para o separador Gráfico:

![Designer Gráfico de otimização 00](../../../images/designer-optimization-chart-00.png)

O gráfico pode ser apresentado numa projeção tridimensional, o que significa que só pode acomodar 3 dimensões. Portanto, se a otimização for realizada sobre 4 ou mais parâmetros, para ver os resultados tem de alterar as dimensões para X e Y.

A dimensão para Z deve ser sempre numérica, ao contrário de X e Y, onde as dimensões podem ser, por exemplo, por [instrumentos](portfolio_optimization.md).

## Como ler um ponto

Selecione duas médias móveis para os períodos X e Y. Associe as coordenadas do ponto a uma linha na tabela. Modifique apenas o indicador do eixo Z. No exemplo, para a combinação 15 e 30, o lucro líquido é 0,36, o lucro máximo é 0,51 e a maior perda é 0,16. Os valores numéricos dos eixos são organizados por magnitude, independentemente da ordenação das linhas.

Segure o botão esquerdo do mouse e arraste para girar a superfície. Rolle para zoom e pressione **Home** para restaurar a vista inicial. O mesmo par de parâmetros retornou −0,32 no dia seguinte. Para testar como o resultado se mantém, mantenha os parâmetros fixos no período de validação.

![Superfície do lucro líquido para dois períodos de médias](../../../images/designer-optimization-surface.png)
