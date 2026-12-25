# Estratégia de volume máximo

Envie [Ticks](../strategies/using_visual_designer/elements/data_sources/ticks.md) para o seu próprio elemento. Armazene o início do minuto, o volume máximo e o preço da transação. A condição `tick.Volume <= _maximum` permite pular os valores menores ou iguais ao máximo. Para verificar, substitua temporariamente por `tick.Volume < _maximum`. Deverá aparecer um ponto de interrupção adicional no depurador quando os volumes forem iguais. As ordens de negociação não são necessárias para a experiência.

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
