# Gráfico

Abra **Dados de mercado → Gráfico**. Selecione o instrumento e as datas de início e fim. Na barra vertical à esquerda, escolha um intervalo para o qual já existam velas armazenadas. Clique em **Procurar**. Para interromper o carregamento, clique em **Parar**.

![Velas de cinco minutos de BTCUSDT na Binance em 18 de dezembro de 2026](../../../images/hydra-chart-pane-00.png)

## Preço e volume

Arraste para baixo o traço curto no centro do separador para dar mais espaço ao preço. A caixa ao lado do nome da série na legenda permite exibir ou ocultar a série sem alterar a altura do painel.

![Os painéis de preço e volume compartilham o eixo de tempo após o ajuste](../../../images/hydra-intraday-chart-volume.png)

Para conferir uma vela na [tabela](view_and_export/candles.md), selecione nela o mesmo instrumento, data e intervalo. Posicione o ponteiro sobre a vela e localize a linha com o mesmo horário de abertura. Compare os preços de abertura, máxima, mínima e fechamento, além do volume.

## Adicionar o ADX

1. Clique em **ƒx** na barra à esquerda e escolha **Adicionar painel**. Um painel com escala própria aparecerá abaixo do volume.
2. Clique com o botão direito dentro do novo painel e escolha **Indicador…**.
3. Pesquise **ADX**, selecione o resultado e mantenha **Período** em 14. Para uma única série, deixe **Seleção automática de velas** marcada. Se houver várias séries, desmarque a opção e escolha as velas após confirmar.

![ADX com período de 14 e seleção automática de velas](../../../images/hydra-chart-adx-picker.png)

O Hydra calcula o [ADX](../../api/indicators/list_of_indicators/adx.md) a partir das velas selecionadas. O painel inferior exibe três linhas. O ADX mede a força da tendência e as linhas DI+ e DI− permitem comparar os movimentos de alta e de baixa. Arraste o separador acima do indicador para cima para ver as linhas em detalhe.

![Velas de BTCUSDT, volume e linhas ADX, DI+ e DI− no mesmo eixo de tempo](../../../images/hydra-chart-adx.png)

Para [calcular e exportar os valores](view_and_export/indicators.md), abra a tabela de indicadores. Veja as ferramentas de desenho em [Gráfico do Terminal](../../terminal/user_interface/components/chart.md).

## Ver também

[Geração de velas](candles_generation.md)

[Visualizar dados de mercado](view_and_export.md)
