# Valor aleatório

![Designer aleatório 00](../../../../../../images/designer-random-00.png)

Este bloco é usado para gerar um valor aleatório.

## Conectores de entrada

- **Acionador** - o sinal (qualquer valor exceto `False`) que determina o momento em que é necessário passar um valor aleatório gerado através do conector de saída.

## Conectores de saída

- **Valor** - um valor aleatório.

## Parâmetros

- **Mín** - o limite mínimo permitido do valor.
- **Máx** - o limite máximo permitido do valor.

![Designer aleatório 01](../../../../../../images/designer-random-01.png)

## Teste ambas as ramificações com entradas determinísticas

Conecte a saída à comparação `> 2`. Defina ambas as fronteiras para 2. Verifique o resultado falso. Em seguida, defina o intervalo de 3 a 4 para verificar a ramificação verdadeira. Apenas depois disso, amplie o intervalo em ambas as laterais do limiar. Os resultados de cada execução podem variar. Para verificação de rentabilidade, utilize dados de entrada reprodutíveis.

![Limites inferior e superior do gerador de números aleatórios](../../../../../../images/designer-random-bounds.png)

## Ver também

[Estratégia de P&L](pnl_strategy.md)
