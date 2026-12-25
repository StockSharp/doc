# Indicador

![Designer indicador 00](../../../../../../images/designer-indicator-00.png)

Este bloco é usado para calcular valores de indicadores.

## Conectores de entrada

- **Quaisquer dados** - um tipo específico de dados com base no qual o indicador selecionado deve ser calculado (dependendo do indicador, pode ser um valor numérico, uma vela, etc.).

## Conectores de saída

- **Indicador** - o valor calculado do indicador, que pode ser usado para apresentação no painel de gráfico ou para cálculos posteriores.

## Parâmetros

- **Tipo de indicador** - um parâmetro usado para selecionar o indicador pretendido e vários parâmetros adicionais que correspondem ao tipo de indicador selecionado. O conjunto destes parâmetros muda quando o tipo de indicador selecionado muda.
- **Final** - passar apenas [valores finais](../../../../../api/indicators.md) do indicador.
- **Formado** - passar apenas valores quando o indicador estiver totalmente [formado](../../../../../api/indicators.md).

![Designer indicador 01](../../../../../../images/designer-indicator-01.png)

## Quando um indicador começa a produzir valores?

Conecte a mesma série de velas fechadas a duas médias móveis simples (SMA) de períodos 3 e 7. Ative **Formado** nos dois indicadores. Crie duas linhas no gráfico e conecte cada uma separadamente. A primeira SMA fica pronta na terceira vela e a segunda na sétima. Compare a média dos três preços de fechamento com o valor da primeira linha. Ao mudar o campo para **Preço mais alto**, o cálculo usa as máximas.

![Duas médias móveis de períodos diferentes na legenda](../../../../../../images/designer-sma-warmup.png)

## Ver também

[Lista de indicadores](../../../../../api/indicators/list_of_indicators.md)
[Condição lógica](logical_condition.md)
