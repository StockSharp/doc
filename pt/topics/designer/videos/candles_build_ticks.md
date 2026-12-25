# Compressão de velas a partir de ticks

Selecione um instrumento dos dados de mercado que tenha ticks preservados. Especifique o intervalo em minutos e defina **Construir a partir de → Ticks**. Repita a busca. Verifique o preço de abertura em relação à primeira transação, o preço de fechamento em relação à última transação, os máximos e mínimos em relação a todos os preços no intervalo. O volume é igual à soma dos volumes de todas as transações.

Crie uma vela de cinco minutos e compare o volume com a soma dos volumes das cinco velas de um minuto do mesmo intervalo. Compare apenas intervalos completos. Se faltar a última vela no limite direito, verifique a [condição de conclusão](../strategies/using_visual_designer/elements/data_sources/candles.md).

![Vela criada com os negócios do intervalo selecionado](../../../images/designer-candles-from-ticks.png)

> [!Video https://www.youtube.com/embed/hSvD3JBuUGE]
