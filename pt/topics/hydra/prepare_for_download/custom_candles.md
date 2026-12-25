# Velas personalizadas

O utilizador pode selecionar um **tipo personalizado** de velas e escolher de forma independente quais velas serão construídas, sendo as velas construídas imediatamente.

![Hydra tipo de vela 00 00](../../../images/hydra-type-candle-00-00.png)

Vejamos um exemplo desta construção. A bolsa **ByBit** não disponibiliza a possibilidade de receber velas com um período de 10 minutos.

![Hydra tipo de vela 00 01](../../../images/hydra-type-candle-00-01.png)

A sequência para obter essas velas:

1. Selecione velas **personalizados**
2. Nas definições, especificamos velas **TF** e um período de 10 minutos
3. No campo **Construir a partir de** especificamos a partir do que as velas serão construídas - **Ticks** (a ByBit não tem registo de ordens) ![Hydra tipo de vela 00 02](../../../images/hydra-type-candle-00-02.png)
4. Definimos o período. Como pode ver, junto ao nome da vela apareceu a indicação **Gerados**.![Hydra tipo de vela 00 03](../../../images/hydra-type-candle-00-03.png)
5. Clique em Iniciar e os dados começam a ser descarregados.![Hydra tipo de vela 00 04](../../../images/hydra-type-candle-00-04.png)
6. Vamos à secção de velas e [ver os dados descarregados](../working_with_data/view_and_export.md).![Hydra tipo de vela 00 06](../../../images/hydra-type-candle-00-06.png)

Como pode ver, os dados foram recebidos com sucesso.

Considere um exemplo em que precisamos de obter uma [RangeCandleMessage](xref:StockSharp.Messages.RangeCandleMessage):

1. Selecione velas **personalizados**.
2. Nas definições, especifique as velas **Faixa** e o valor 10.
3. No campo **Construir a partir de** especificamos a partir do que as velas serão construídas - **Ticks**.![Hydra tipo de vela 00 07](../../../images/hydra-type-candle-00-07.png)
4. Definimos o período.
5. Clique em Iniciar e os dados começam a ser descarregados.![Hydra tipo de vela 00 08](../../../images/hydra-type-candle-00-08.png)
6. Vamos à secção de velas e [ver os dados descarregados](../working_with_data/view_and_export.md).![Hydra tipo de vela 00 09](../../../images/hydra-type-candle-00-09.png)

## Defina um intervalo de sete minutos

Escolha as velas do quadro de tempo. Defina dias, horas e segundos para zero, depois insira 7 no campo de minutos. Se você ver um único campo e o tipo de vela de tick estiver selecionado, o valor conta as operações. Verifique o tipo antes de salvar. Escolha os dados de entrada e verifique a cobertura para as datas que precisa. Uma fonte que fornece velas de 1 minuto e 5 minutos pode não ter uma série de 7 minutos.
