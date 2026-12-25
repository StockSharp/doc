# Emulação

Para o primeiro teste histórico, abra **Emulação**. A Shell lerá a história do disco e simulará as execuções de ordens. Não é necessário conectar-se a um corretor.

## Parâmetros da execução

1. Clique **+** e selecione a estratégia SMA. Para sua lógica, você pode [abrir o modelo de código e iniciar o depurador](../create_strategy.md).
2. Abra o ícone de engrenagem na linha de estratégia. Na seção **Configurações → Parâmetros**, defina o instrumento para `BTCUSDT@BNBFT`, o portfólio para `backtest`, o volume para 1, velas com intervalos de 15 minutos e médias móveis sobre 30 e 80 velas. Se apenas parte da lista for visível, arraste a borda do painel superior para cima.
3. Abra a aba **Histórico**. Selecione o período de 1 de março a 31 de março de 2024. No build com formatação de data americana, 2 de março aparece como `3/2/2024`. Verifique a data usando o calendário à direita do campo.

![Carteira, volume, intervalo de velas e períodos da SMA](../../../images/shell-emulation-settings.png)

## Onde encontrar dados históricos

Para o exemplo, [StockSharp.Samples.HistoryData 5.0.3](https://www.nuget.org/packages/StockSharp.Samples.HistoryData/5.0.3) é usado. Se Shell inseriu o caminho para este pacote durante a primeira inicialização, mantenha-o como está. Se você mover o programa para outro computador, verifique a presença dos dados lá.

A pasta `HistoryData` deve conter `B/BTCUSDT@BNBFT/2024_03_01` e as pastas dos dias seguintes de março. Selecione **HistoryData** como diretório raiz e **Binary** como formato dos dados. Confira as duas partes do identificador, inclusive o código da bolsa após `@`. O conjunto contém velas de um minuto e negócios. Não é preciso criar um arquivo para cada intervalo.

![Pasta de dados históricos, intervalo de março e formato binário](../../../images/shell-sma-history-00.png)

| Parâmetro | O que define |
|---|---|
| **Caminho do histórico** | pasta da qual a execução lê velas e ticks |
| **De**, **Até** | limites do período de teste histórico. No exemplo, de 1 de março a 31 de março, o cálculo termina às 00:00 UTC em 31 de março. Para incluir o dia inteiro de 31 de março, defina a fronteira superior para 1 de abril |
| **Formato de armazenamento** | de que forma o histórico está no disco |
| **Corresponder ao tocar** | a condição para a execução de uma ordem limitada ao atingir seu preço |
| **Verificar o estado da negociação** | Verifica o estado da sessão na praça de negociação ao enviar a ordem. |
| **Atraso** | quanto de tempo do modelo passará antes de processar a ordem |

## Teste o modelo de execução com uma ordem

![Ajustes do modelo de execução da simulação](../../../images/shell-model-parameters.png)

Para verificar **Corresponder ao tocar**, a ordem limit deve já estar presente na fila. No exemplo, o melhor lance de compra no livro de ofertas é 99 e o melhor lance de venda é 101. Uma ordem limit de uma unidade a 100 permanece na fila. Um segundo depois, ocorre uma operação a 100, e um segundo depois, ocorre outra operação a 99.

| Condição | Quando uma ordem de compra no valor de 100 foi executada |
| --- | --- |
| Execução ao tocar o limite ativada | No primeiro negócio, ao preço da ordem |
| Execução ao tocar o limite desativada | No segundo negócio, quando o preço de mercado ficou abaixo do limite |

Se você colocar imediatamente uma ordem de compra em 101 ou 102, ela encontrará uma ordem de venda em 101 e será executada em 101 nos dois modos. Essa ordem é conveniente para testar duas outras configurações. Mude-as uma de cada vez.

- No campo **Atraso**, defina três segundos. No exemplo, a ordem é enviada às 00:00:00 UTC. O próximo evento no histórico chega cinco segundos depois. A execução no **Meus negócios** tem a hora de 00:00:03 UTC. O atraso é medido pelo tempo de simulação.
- Habilitar **Verificar o estado de negociação**. Se os dados de nível 1 informarem uma pausa de negociação para o instrumento antes do envio da ordem, o emulador rejeita a ordem. Abra **Ordens** e verifique a razão da rejeição. Este teste exige dados históricos que incluam mensagens de estado do instrumento.

## Execução

Clique no botão verde Iniciar. Na aba **Gráfico**, localize a interseção das médias móveis e compare com o marcador de negócio. O preço de execução pode diferir do preço da vela no momento em que foi gerado o sinal.

![Velas e execuções nos cruzamentos das médias](../../../images/shell-backtest-chart-00.png)

Para uma média móvel a longo prazo, são necessárias 80 velas fechadas. Em um intervalo de 15 minutos, isso corresponde a 20 horas de história contínua. As primeiras velas aparecem antes de a média móvel a longo prazo estar pronta. Se não houver negociações durante todo o período, verifique as datas, o código da bolsa, a pasta raiz e o formato de armazenamento dos dados.

## Como verificar o lucro

Para reconciliação, obtenha os resultados das operações fechadas em um único momento, some a reavaliação da posição aberta e subtraia uma vez a comissão. No Shell com o painel combinado **Estatísticas · Lucro/Loss**, a tabela e o gráfico são exibidos lado a lado.

Nesta rodada, **16 254,20 + 245,70 − 161,07 = 16 338,83**. Com capital inicial de 10 milhões, a rentabilidade arredonda-se para 0,16%. Analisar apenas as operações fechadas exclui a posição aberta. Para examinar uma linha, desmarque os outros itens na legenda.

![Lucro líquido e ponto final da curva no mesmo painel](../../../images/shell-backtest-statistics-00.png)

Na construção feita a partir da primeira aula de vídeo com `StockSharp.Studio.Controls.ViewModels 5.0.8`, **Estatísticas** e **Lucro/Prejuízo** abrem em abas separadas. A linha verde mostra o resultado das operações fechadas após a comissão, **16 254,20 − 161,07 = 16 093,13**. Uma série separada mostra a variação do valor da posição aberta. Compare os valores da legenda para a mesma data, especialmente se a posição final for não nula.

![Curva de resultados da SMA](../../../images/shell-sma-curve-00.png)

## Como verificar uma execução

No **Ordens**, encontre a operação desejada por tempo e número. Compare o volume com o saldo. Uma ordem pode ser executada em várias transações.

![Primeira ordem a mercado com volume, saldo e estado](../../../images/shell-sma-orders-00.png)

Em **Meus negócios** encontre o mesmo número de ordem. Compare o preço e o volume de cada transação com as marcações no gráfico.

![Primeiras execuções de 2 e 3 de março com os números das ordens](../../../images/shell-sma-trades-00.png)

Na primeira execução, em 2 de março às 06:45, o robô vendeu uma unidade a 62 209,40. Em 3 de março às 06:30 comprou duas a 62 083,90. Uma encerrou a posição vendida e a outra abriu uma posição comprada. O resultado da parte encerrada antes da comissão foi **(62 209,40 − 62 083,90) × 1 = 125,50**. O zero na linha da ordem a mercado não indica o preço de execução.

## Como verificar a comissão

Para a estratégia SMA integrada, o método `BuiltInStrategies.TryGetCommissionPerTrade` define uma comissão de 4,13 por negócio. Na seção **Comissões** das configurações do emulador, o número de **regras adicionais** é especificado. Para 39 negócios sem regras adicionais, uma comissão de 39 × 4,13 = 161,07 foi cobrada.

1. Clique no lápis na linha **Comissões**. Selecione **Negócio**, clique em **+**, e selecione a nova linha.
2. Defina uma comissão absoluta de 1 e um mínimo de zero. Para a regra **Negócio**, uma execução com volume de 2 é contada uma vez. Para cálculos proporcionais ao volume, há um tipo separado **Negócio (volume)**.
3. Clique em **OK** e execute o teste para o mesmo mês. Compara o número de execuções, em seguida, a linha **Comissão** na aba **Estatísticas**.

![Comissão fixa de uma unidade por execução](../../../images/shell-sma-commission-00.png)

A contagem de negócios permaneceu em 39. A comissão subiu para **39 × (4,13 + 1) = 200,07**. Restaure as configurações originais antes do próximo exercício.

## Como verificar a regra de risco

Para a SMA com volume 1, a primeira execução abre uma posição de uma unidade. Para passar de uma posição curta para uma posição longa, é necessária a compra de duas unidades. Este exemplo permite que você verifique o limite de volume de **uma ordem**.

1. Após o teste de controle, abra **Configurações → Riscos**. Na lista inferior, selecione **Volume da ordem** e clique em **+**.
2. Defina o volume para 2 e a ação **Parar de negociar**. Um valor zero desativa a verificação de volume. Uma threshold positiva inclui a fronteira em si.

![Interrupção das operações para ordens de duas unidades ou mais](../../../images/shell-risk-limit-00.png)

3. Repita o teste com as configurações originais para março. No nosso teste histórico, a primeira ordem de venda foi executada. Para os próximos tentativas de compra de duas unidades na coluna **Estado**, apareceu **Erro**.

![Venda executada e ordens de reversão rejeitadas](../../../images/shell-risk-orders-00.png)

4. Compare **Meus negócios**, **Posição** e o [registro](log.md). No lugar das 39 execuções, restaram uma venda e 38 avisos. A posição continuou em −1. A ação selecionada, por si só, não encerrou a posição.
5. Para retornar às condições iniciais, selecione a regra adicionada e clique no cruzamento vermelho à direita do sinal de mais. Execute novamente o teste histórico.

## Compare dois robôs de negociação

Clique **+** novamente e selecione **StairsTrend**. Se apenas uma linha for visível, arraste a borda inferior da tabela para baixo. Para cada robô separadamente, verifique o instrumento, o volume, o intervalo da vela, as datas, as comissões e as regras de risco. Execute as linhas sequencialmente para conferir os resultados.

![Duas execuções independentes com seus contadores](../../../images/shell-two-runs-00.png)

Salve os resultados de cada teste histórico. Em seguida, execute ambas as estratégias simultaneamente. Alternar entre suas linhas para visualizar os gráficos e **Meus negócios**. Com dados iniciais idênticos, as operações executadas por cada robô devem corresponder aos resultados separados do teste histórico.

![Resultados de SMA e StairsTrend no mesmo espaço de trabalho](../../../images/shell-simultaneous-check.png)

| Estratégia | Número de operações | Posição final | Resultado incluindo comissão |
| --- | ---: | ---: | ---: |
| SMA com períodos 80 e 30 | 39 | −1 | 16 338,83 |
| StairsTrend com comprimento de sequência de 3 | 203 | −1 | −2 591,89 |

Em dois testes históricos concorrentes sobre o histórico de março, o tempo, a direção, o preço e o volume de cada operação coincidiram com os resultados dos testes históricos individuais. Ao ser repetido, compare esses campos, mesmo que os contadores finais sejam iguais.

O nome do portfólio é o mesmo nas duas linhas, `backtest`. Cada robô neste exemplo possui seu próprio saldo inicial de 10 000 000. Os saldos finais não podem ser somados como resultados em uma única conta.

## Gerar um sinal a partir de um índice

Selecione **SMA Index**. No campo **Expressão do índice**, insira `BTCUSDT@BNBFT + TONUSDT@BNBFT`. Para este exemplo, os dados históricos para ambos os contratos devem estar presentes na mesma pasta e cobrir as mesmas datas.

![Parâmetros de SMA Index com a soma de dois preços](../../../images/shell-index-00.png)

As médias são calculadas com base na soma dos preços. Quando um sinal é detectado, o robô envia ordens separadas para cada componente do índice. Em **Meus negócios**, verifique os códigos das ordens, timestamps, direções e números das ordens. No teste fornecido, houve 94 execuções, duas por cada um dos 47 sinais. Em casos de execução parcial, o número de linhas por sinal pode variar.

![Duas vendas simultâneas com números de ordem diferentes](../../../images/shell-index-fills-00.png)

Atualizações para dois instrumentos podem chegar em minutos diferentes. Por exemplo, em 2 de março de 2024, às 08:02 UTC, os dados de preço estavam disponíveis para BTCUSDT, enquanto não havia registro para TONUSDT nesse minuto. Durante a verificação manual, não substitua zero por dados ausentes. Para a 80ª vela do índice, o horário de abertura foi às 08:15 UTC, o último valor recebido foi às 08:16, e a estratégia processou a vela às 08:17. Associe os sinais aos horários de processamento e verifique separadamente as execuções para cada contrato.

Se as velas estão pressionadas contra a borda superior do gráfico, desmarque a opção **Negócio** na legenda. Os preços de dois contratos diferem significativamente, e os marcadores de negócio participam do cálculo da escala geral. A tabela de execução permanecerá.

![Velas do índice e duas médias móveis](../../../images/shell-index-scale-00.png)

## Conteúdo recomendado

[Otimização](optimization.md)

[Tempo real](real_time.md)
