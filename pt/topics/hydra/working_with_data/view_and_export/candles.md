# Velas

O Hydra pode gerar velas a partir de negócios baixados e exportar os resultados. O guia de geração de velas explica a escolha do tipo de vela e de seus parâmetros.

Consulte a secção [Geração de velas](../candles_generation.md).

## Como ler um dia salvo

Abra **Dados de mercado → Velas**. Escolha `BTCUSDT@BNB` e um dia com dados já salvos pela fonte. Defina o intervalo de 5 minutos e selecione **Construir a partir de → Não construir**. Clique em **Pesquisar**. Se mantiver o intervalo de 1 minuto e houver apenas velas de cinco minutos no disco, aparecerá a mensagem **Sem dados**.

![Horário de abertura, preços, volume e estado das velas de cinco minutos](../../../../images/hydra-five-minute-bars.png)

Para negociação sem interrupção, um dia de 00:00 a 23:55 UTC contém 288 intervalos de cinco minutos. Na hora de Moscou, isso corresponde a 03:00 a 02:55 do dia seguinte. A mudança de data no final da tabela é devida à zona horária.

## Verifique um intervalo de quinze minutos

Use três velas fechadas com início às 03:00, 03:05 e 03:10. Tome a abertura da primeira e o fechamento da terceira. Das três máximas escolha a maior, e das mínimas a menor. Some os três volumes. Compare esses cinco valores com os da vela de quinze minutos das 03:00. No dia de referência, os 96 intervalos coincidiram.
