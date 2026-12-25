# Estratégia de P&L

![Captura de ecrã de Estratégia de P&L](../../../../../../images/designer-strategypnldiagramelement-00.png)

O elemento fornece informações de P\/L da estratégia.

## Conectores de saída

- **P\/L não realizado** - é o valor numérico do lucro\/perda não realizado.
- **P\/L realizado** - é o valor numérico do lucro\/perda realizado.
- **Comissão** - é o valor numérico da comissão.

## Como verificar três resultados

Coloque pontos nos outputs da parte realizada, da parte não realizada e da comissão. Quando uma posição estiver aberta, compare a variação de valor com o preço do instrumento. Após a fechatura completa, a parte não realizada é resetada para zero.

Para verificar o resultado líquido, some os componentes realizados e não realizados e subtraia uma vez a comissão. Na verificação de controle: −0,76 + 0 − 0,20 iguala −0,96. Compare isso com as [estatísticas](../../../../user_interface/components/statistics.md) no mesmo momento.

![Lucro realizado, lucro não realizado e comissão no diagrama](../../../../../../images/designer-pnl-components.png)

## Conteúdo recomendado

[Valor anterior](prev_value.md)
