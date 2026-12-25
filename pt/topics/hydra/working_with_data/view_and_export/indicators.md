# Indicadores

No painel que aparece, selecione o instrumento, o intervalo temporal de interesse, especifique o tipo de dados a partir do qual o indicador será construído, defina o [indicador](../../../api/indicators/list_of_indicators.md) e os respetivos parâmetros, e depois clique no botão ![Hydra botão Procurar](../../../../images/hydra-find.png):

![Hydra exportar indicador](../../../../images/hydra-export-indicator.png)

Para ver o gráfico dos valores, basta clicar no botão ![Captura de ecrã de Indicadores](../../../../images/hydra-candles.png).

![Hydra exportar visualização de indicador](../../../../images/hydra-export-indicator-view.png)

Os valores recebidos podem ser [exportados para o formato necessário](../export_data.md).

## Verificação de cálculo

Para a SMA com período de 3, some os três preços de fechamento iniciais e divida por 3. Para o segundo valor completo, exclua o primeiro preço de fechamento e adicione o quarto. Alinhe os pontos pelo tempo da vela. Ao mudar de cinco minutos para quinze minutos, o mesmo período de 3 agora cobre 45 minutos em vez de 15.

![Parâmetros da SMA e valores por horário](../../../../images/hydra-indicator-values.png)
