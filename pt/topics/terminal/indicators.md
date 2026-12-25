# Indicadores

Terminal utiliza o catálogo de indicadores do StockSharp para análise técnica. O catálogo contém links para cada indicador e explica o que ele calcula.

Consulte [Lista de indicadores](../api/indicators/list_of_indicators.md)

## Superpor o indicador sobre o preço ou usar uma área separada

Para uma média móvel, selecione a área da vela no [gráfico](user_interface/components/chart.md) e adicione um indicador via **ƒx**. Especifique a série na qual a linha será calculada. Para o RSI, adicione uma área de preço abaixo do preço e, em seguida, chame o indicador especificamente nessa área. Verifique que o RSI agora possui sua própria escala.

Ao lidar com múltiplas séries, verifique o instrumento, o intervalo e a fonte. Uma linha baseada em velas de cinco minutos com configuração de 20 períodos e uma linha com o mesmo período baseada em velas de quinze minutos cobre diferentes durações históricas.
