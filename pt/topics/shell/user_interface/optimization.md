# Otimização

O separador **Otimização** escolhe os parâmetros da estratégia por pesquisa exaustiva: executa a mesma estratégia no mesmo histórico tantas vezes quantas as combinações de parâmetros e mostra o resultado de cada execução.

![Shell otimização](../../../images/shell-optimization-00.png)

A otimização só está disponível na área [Emulação](emulation.md). Em [Tempo real](real_time.md) este separador não existe: com uma ligação real não há com que iterar os parâmetros.

## O que iterar

A tabela de parâmetros enumera os parâmetros da estratégia selecionada que podem ser iterados. Um parâmetro participa na iteração apenas se estiver assinalado; para um assinalado definem-se o início, o fim e o passo. O que se pode introduzir depende do tipo de parâmetro: num número inteiro são valores inteiros; num booleano, apenas dois valores.

À direita dos botões definem-se os limites da iteração:

| Campo | O que define |
|---|---|
| **Execuções** | quantas execuções fazer no máximo; 0, sem limite |
| **Lote** | quantas execuções realizar em simultâneo |

O número de combinações é recalculado à medida que os parâmetros são assinalados, pelo que se vê de antemão em que resultará a iteração.

## Progresso da iteração

O botão **Otimização** inicia a iteração e **Cancelar** para-a. A barra de estado indica o que está a acontecer: a iteração está a ser planeada, estão a ser feitas tantas execuções, a iteração parou depois de tantas execuções, a iteração não produziu nenhuma execução. A barra ao lado mostra quanto foi percorrido.

## Resultado

O resultado é mostrado de três formas ao mesmo tempo:

- uma tabela em que cada linha é uma execução com os seus valores de parâmetros, o lucro final e a curva de rendibilidade;
- uma superfície segundo dois parâmetros escolhidos;
- a mesma superfície sob a forma de mapa de calor.

Ao selecionar uma linha da tabela é mostrada a curva de rendibilidade dessa execução.

## Como diferenciar um teste histórico concluído de um interrompido

Para verificação rápida, defina a média móvel longa para 80. Marque apenas a curta e defina a faixa de 10 a 40 com passo de 10. Isso resultará em quatro combinações. Defina **Lote** para 1 para que os valores sejam verificados sequencialmente. Mudar o tamanho do lote não afeta o número de combinações.

Pare o teste histórico durante a segunda passagem. Ao lado da tabela, é visível quantas variantes já foram calculadas completamente. Neste exemplo, uma das quatro calculações foi concluída.

![Período da média móvel curta de 10 a 40 em passos de 10](../../../images/shell-optimization-stop-settings.png)

Na aba **Resultados**, a primeira variante mostra 100% na coluna **Progresso**, enquanto a segunda fica presa em 14%. A porcentagem depende do momento em que é pressionado **Desfazer**. A linha da segunda variante exibe resultados apenas para a parte da história já processada.

![Primeira execução concluída e segunda interrompida](../../../images/shell-optimization-interrupted.png)

Repita a execução no mesmo [período de emulação](emulation.md) sem interrompê-la. Com uma média móvel curta de 20 velas, o lucro máximo foi de 5 423,12 no momento da interrupção. Atingiu 17 269,92 na execução completa. O lucro líquido no final da execução foi de 10 340,55.

Compare a mesma métrica entre os lançamentos concluídos. Das quatro variantes, o período 30 gerou o maior lucro líquido, 16 338,83.

## Como comparar duas médias móveis

Abra o [exemplo de SMA no histórico da Binance](emulation.md). Para a seleção de parâmetros, especifique **De** e **Até** como 1 de março e 16 de março de 2024. Para verificação separada, deixe os dias 17 a 31 de março. Remova a regra adicional de comissão do exercício anterior.

| Parâmetro | De | Até | Passo | Valores |
|---|---:|---:|---:|---:|
| MA Longo | 40 | 120 | 20 | 5 |
| MA Curto | 10 | 30 | 10 | 3 |

1. Marque apenas estas duas linhas. Quando a média móvel curta estiver abaixo de 40, o par 40 e 40 será incluído. Não há interseções entre duas linhas idênticas. Portanto, limite a média móvel curta a 30.
2. Certifique-se de que o número de iterações sob a tabela seja especificado como **15**. Mantenha o campo **Execuções** em 0 e defina o campo **Lote** para 1 para execução sequencial.
3. Clique em **Otimização**. Aguarde que todos os testes históricos sejam concluídos.

![Intervalos de parâmetros da SMA e testes de otimização concluídos](../../../images/shell-sma-search-00.png)

Rolle a tabela para a direita, ordene a coluna **Lucro líquido** em ordem decrescente e destaque a primeira linha. Volte ao início da tabela para ler os períodos. A coluna **Lucro máximo** mostra o valor máximo durante o teste histórico. Com base nisso, é possível determinar uma ordem alternativa.

Abra **Gráfico** e selecione a mesma métrica **Lucro líquido** para o eixo Z. Acesse **Mapa de calor**. Na linha inferior, localize as colunas 80 e 60. Cada célula corresponde a um par de parâmetros.

![Lucro líquido por períodos das médias longa e curta](../../../images/shell-sma-heatmap-00.png)

## Testar em outro intervalo de datas

Corrija ambos os cenários até que novos resultados sejam visualizados. Mova **Até** para 31 de março, em seguida **De** para 17 de março. Para a média móvel longa, defina limites em 60 e 80 com um passo de 20. Para a média móvel curta, especifique 30 nos dois campos. Isso resultará em dois testes históricos. Compare as linhas pelos valores dos parâmetros, já que a ordem pode mudar.

![Dois testes de validação com o mesmo período curto](../../../images/shell-sma-validation-00.png)

| Long / Short | Lucro líquido na seleção | Lucro líquido na validação | Maior drawdown na validação |
|---|---:|---:|---:|
| 80 / 30 | 7 282,60 | 8 963,50 | 5 686,60 |
| 60 / 30 | 6 980,00 | 4 243,80 | 7 559,00 |

Estes são os valores da tabela de testes históricos específicos do Shell. Apenas um período foi alterado, portanto, nesta versão a superfície não possui eixo secundário e o mapa térmico pode permanecer vazio. Veja a aba **Resultados**.

Cada execução começa recalculando as médias do zero e sem transportar posições da execução anterior. Não é possível somar dois totais para obter o resultado de um teste histórico contínuo. Neste exercício, todo o mês já foi visto na primeira aula sobre simulação. Para verificação independente de uma nova estratégia, defina previamente um período cujos resultados ainda não foram examinados.

## Conteúdo recomendado

[Emulação](emulation.md)
