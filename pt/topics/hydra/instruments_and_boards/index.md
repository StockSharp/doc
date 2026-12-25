# Índice

Com o [Hydra](../../hydra.md), pode criar o seu próprio índice.

No menu **Dados de mercado**, selecione a opção **Instrumentos**; aparece o painel **Instrumentos**.

Antes de criar o **Índice**, verifique que dados de mercado estão disponíveis. Selecione o caminho onde os dados estão armazenados e veja sequencialmente os instrumentos que devem participar no cálculo do índice. Se existirem lacunas, descarregue os dados de mercado necessários a partir de uma fonte de dados suportada.

![Hydra verificação de dados de futuros contínuos](../../../images/hydra-continuous-futures-check-data.png)

Como exemplo, considere o índice de rácio de instrumentos AAPL@NYSE\/GOOG@NYSE.

1. O primeiro passo é criar o **Índice**. No painel **Instrumentos**, clique no botão **Novo índice** ![Hydra índice de instrumento 00](../../../images/hydra-index-sec-00.png).
2. Aparece a seguinte janela: ![Hydra índice de instrumento](../../../images/hydra-index-sec.png)
3. Para criar o instrumento **Índice**, especifique um nome e adicione a fórmula matemática para uma combinação de vários instrumentos. Juntamente com os operadores matemáticos padrão, pode utilizar as seguintes funções:
   - **abs(a)** - Devolve o valor absoluto de um número.
   - **acos(a)** - Devolve o ângulo cujo cosseno é igual ao número especificado.
   - **asin(a)** - Devolve o ângulo cujo seno é igual ao número especificado.
   - **atan(a)** - Devolve o ângulo cuja tangente é igual ao número especificado.
   - **ceiling(a)** - Devolve o menor inteiro que é maior ou igual ao número especificado.
   - **cos(a)** - Devolve o cosseno do ângulo especificado.
   - **exp(a)** - Devolve o valor de **e** elevado à potência especificada.
   - **floor(a)** - Devolve o maior inteiro que é menor ou igual ao número especificado.
   - **log(a)** - Devolve o logaritmo natural (base **e**) do número especificado.
   - **log10(a)** - Devolve o logaritmo de base 10 do número especificado.
   - **max (a, b)** - Devolve o maior de dois números decimais.
   - **min(a, b)** - Devolve o menor de dois números decimais.
   - **pow(a, b)** - Devolve o número especificado elevado à potência especificada.
   - **sign(a)** - Devolve um inteiro que indica o sinal do número especificado.
   - **sin(a)** - Devolve o seno do ângulo especificado.
   - **sqrt (a)** - Devolve a raiz quadrada do número especificado.
   - **tan(a)** - Devolve a tangente do ângulo especificado.
   - **truncate(a)** - Calcula a parte inteira do número especificado.
4. Introduza a operação matemática que será utilizada para calcular o índice. ![Hydra índice de instrumento 01](../../../images/hydra-index-sec-01.png)
5. Em seguida, selecione a opção [Velas](../working_with_data/view_and_export/candles.md) do menu **Dados de mercado**, selecione o instrumento **Índice** criado e o período dos dados, defina **Elemento composto** no campo **Criar a partir de:** e depois clique em ![Hydra botão Procurar](../../../images/hydra-find.png). ![Hydra índice de vela](../../../images/hydra-index-candle.png)

Os dados gerados podem ser exportados para os formatos Excel, XML ou TXT. A exportação é feita através da lista pendente.

![Hydra exportação](../../../images/hydra-export.png)

## Verifique a fórmula para uma única vela

Para criar uma relação entre dois preços de spot, digite `BTCUSDT@BNB / ETHUSDT@BNB`. Após o sinal de divisão, comece a digitar o segundo código e selecione a bolsa desejada nas sugestões. Clique **Verificar**. No caso de um erro, verifique primeiro se ambos os itens existem na lista de referência.

![Fórmula de índice validada com dois ativos](../../../images/hydra-ratio-index.png)

Abra ambas as séries com o mesmo intervalo e fuso horário. Alinhe as linhas pelo horário de abertura. Divida o preço de fechamento do BTCUSDT pelo preço de fechamento do ETHUSDT para o mesmo intervalo. Se uma vela estiver faltando, as linhas adjacentes na ordem podem corresponder a momentos diferentes.
