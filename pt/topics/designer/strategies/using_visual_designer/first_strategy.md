# Primeira estratégia

Para criar esquemas de estratégias e elementos compostos, e para testar as estratégias obtidas em dados históricos, pode utilizar um exemplo da estratégia de média móvel (SMA). Este exemplo permite percorrer um ciclo completo desde a criação da estratégia até ao seu teste e depuração. A estratégia de média móvel (SMA) pode ser encontrada na pasta **Backtest** do painel **Esquemas**.

1. Criar uma nova estratégia a partir dos cubos, conforme descrito em [Utilização de código](../using_code.md). Para adicionar uma nova estratégia, clique no botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01.png) no separador **Geral** e selecione **Estratégia**. Em alternativa, clique com o botão direito do rato na pasta **Backtest** no painel **Esquemas** e clique no botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01.png) no menu pendente.

![Designer Criação de uma estratégia 00](../../../../images/designer-creation-of-strategy-00.png)

Depois de clicar no botão **Adicionar** ![Designer Painel de circuitos 01](../../../../images/designer-panel-circuits-01.png) na pasta **Backtest** do painel **Esquemas**, aparecerá uma nova estratégia. Na área de trabalho, aparece um novo separador com uma estratégia; ao mudar para ele, o separador **Backtest** será aberto automaticamente no friso. O nome da estratégia muda-se com a opção **Renomear** do menu de contexto do painel **Esquemas**, e a breve descrição introduz-se diretamente na coluna **Descrição** deste painel.

![Designer Criação de uma estratégia 01](../../../../images/designer-creation-of-strategy-01.png)

2. Na aba do esquema, abra **Paleta** e **Parâmetros de elemento**. Se um painel estiver recolhido na borda, clique na guia lateral e depois no alfinete do cabeçalho para mantê-lo aberto.

   ![Botões para fixar os painéis do esquema](../../../../images/designer-algorithm-creation-of-elements-13.png)

![Designer Criação algorítmica de cubos 00](../../../../images/designer-algorithm-creation-of-elements-00.png)

3. A essência da estratégia de média móvel (SMA) é a seguinte:

- Existem duas médias móveis com períodos de cálculo diferentes, uma SMA longa e uma SMA curta. No exemplo, o cubo [Indicador](elements/common/indicator.md) da SMA longa chama-se **SMA longo**, com um período de 80 velas, e a SMA curta chama-se **SMA curto**, com um período de 10 velas.
- Quando uma média móvel curta cruza uma longa de baixo para cima, abre-se uma posição longa.
- Quando uma média móvel curta cruza uma longa de cima para baixo, abre-se uma posição curta.
- Se existir uma posição oposta no momento em que é recebido um sinal para abrir uma posição, inverte-se a posição.

4. Para todas as estratégias, são necessários um instrumento e uma carteira, que serão utilizados para os negócios. Deve adicioná-los do painel **Paleta** ao painel **Designer**. No exemplo, o cubo [Variável](elements/data_sources/variable.md) com o tipo **Instrumento** chama-se **Instrumento**, e o cubo [Variável](elements/data_sources/variable.md) com o tipo **Carteira** chama-se **Carteira**. Os cubos **Instrumento** e **Carteira** têm a caixa de verificação **Parâmetros** marcada por predefinição; ela encontra-se nas definições avançadas do cubo (ligação **Configurações avançadas** do painel **Parâmetros de elemento**). Quando a caixa de verificação está selecionada, o cubo obtém o valor a partir das definições da estratégia. Se não selecionar a caixa de verificação, deve introduzir manualmente os valores do instrumento e da carteira. Se deixar o campo **Valor** do cubo [Variável](elements/data_sources/variable.md) vazio e não definir a caixa de verificação dos parâmetros, durante o teste a estratégia emitirá um erro relativo ao valor não definido do cubo [Variável](elements/data_sources/variable.md).

![Designer Criação algorítmica de cubos 01](../../../../images/designer-algorithm-creation-of-elements-01.png)

Se precisar de utilizar vários instrumentos ou carteiras na estratégia, então, para cada cubo, deve desmarcar a caixa **Parâmetros** e definir o valor do instrumento ou da carteira.

![Designer Criação algorítmica de cubos 02](../../../../images/designer-algorithm-creation-of-elements-02.png)

![Designer Criação algorítmica de cubos 03](../../../../images/designer-algorithm-creation-of-elements-03.png)

5. Depois de adicionar o instrumento e a carteira, deve adicionar dois cubos [Indicador](elements/common/indicator.md), selecionar o tipo SMA, nomear o primeiro **SMA longo**, definir o período de 80 velas, nomear o segundo **SMA curto** e definir o período de 10 velas.

![Designer Criação algorítmica de cubos 04](../../../../images/designer-algorithm-creation-of-elements-04.png)

6. Para que os indicadores funcionem, passe-lhes uma série de velas. Para isso, crie o cubo [Velas](elements/data_sources/candles.md). No exemplo, são utilizadas apenas velas formadas com um período de 5 minutos.

![Designer Criação algorítmica de cubos 05](../../../../images/designer-algorithm-creation-of-elements-05.png)

7. Depois de adicionar os indicadores, precisa de adicionar dois cubos que definem os cruzamentos dos indicadores. Estes são os cubos [Cruzamento](elements/common/crossing.md) dos elementos compostos. O primeiro cubo chama-se **Cruzamento ascendente**. Define o cruzamento de baixo para cima. O indicador **SMA curto** é passado para a entrada superior do cubo, e o indicador **SMA longo** para a entrada inferior. O operador CurrComparison é definido para um valor maior, e o operador PrevComparison é definido para menor ou igual. O segundo cubo chama-se **Cruzamento descendente**; define o cruzamento de cima para baixo. O indicador **SMA curto** é passado para a entrada superior do cubo, e o indicador **SMA longo** para a entrada inferior. O operador CurrComparison é definido para um valor menor, e o operador PrevComparison é definido para maior ou igual.

![Designer Criação algorítmica de cubos 06](../../../../images/designer-algorithm-creation-of-elements-06.png)

8. Adicione o [Gráfico](elements/common/chart.md) para apresentar visualmente velas, indicadores e negócios. Adicione elementos de apresentação para velas, dois indicadores e negócios ao [Gráfico](elements/common/chart.md).

![Designer Criação algorítmica de cubos 07](../../../../images/designer-algorithm-creation-of-elements-07.png)

9. Como origem dos negócios para apresentação no gráfico, é utilizado o cubo **Negócios** da estratégia. No exemplo, chama-se **Negócios por estratégia**.

![Designer Criação algorítmica de cubos 08](../../../../images/designer-algorithm-creation-of-elements-08.png)

10. Para abrir uma posição, adicione dois cubos [Registo de ordem](elements/orders/register.md). O primeiro cubo destina-se à compra por ordem de mercado. São passados para a entrada deste cubo: o **Instrumento**, o sinal para abrir uma posição proveniente do cubo de cruzamento **Cruzamento ascendente**, a **Carteira** e o volume da ordem. O segundo cubo destina-se à venda por ordem de mercado. São passados para a entrada deste cubo: o **Instrumento**, o sinal para abrir uma posição proveniente do cubo de cruzamento **Cruzamento descendente**, a **Carteira** e o volume da ordem.

![Designer Criação algorítmica de cubos 09](../../../../images/designer-algorithm-creation-of-elements-09.png)

11. Ao ligar os elementos acima com linhas ([Linhas](lines.md)), obtém-se um esquema sem ter em conta a posição atual da estratégia. Nessa condição, acumulará uma quantidade excessiva de lotes.

![Designer Criação algorítmica de cubos 10](../../../../images/designer-algorithm-creation-of-elements-10.png)

Para controlar a posição, precisa de adicionar o cubo [Posição](elements/positions/current.md), para cuja entrada são passados **Instrumento** e **Carteira**.

![Designer Criação algorítmica de cubos 11](../../../../images/designer-algorithm-creation-of-elements-11.png)

Para processar a posição atual, pode utilizar o esquema pronto descrito em [Obter posição atual](schema_samples/get_current_position.md). Este esquema determina o valor efetivo do volume de ordem necessário. Se a posição tiver de ser invertida, devolve o dobro do valor da carteira.

12. Como resultado, a estratégia concluída fica assim:

![Designer Criação algorítmica de cubos 12](../../../../images/designer-algorithm-creation-of-elements-12.png)

## Fechar ou inverter uma posição com um sinal

Deixe a fonte de sinal inalterada e realize dois testes históricos com uma posição inicial nula. Abra uma posição longa de uma unidade. Quando o próximo sinal reverso ocorrer, compare as duas condições do bloco [Modificar Posição](elements/positions/modify.md).

| Condição | Volumes de vendas | Nova posição |
|---|---:|---:|
| Fechar | 1 | 0 |
| Inverter | 2 | −1 |

Ao inverter de +2 para -2, o volume de vendas é igual a 4. Para verificar, considere a posição realmente executada. Antes de reentrar, verifique [ordens ativas](elements/positions/current.md).

![Condição de alteração da posição nas configurações da ordem](../../../../images/designer-exit-condition.png)

## Conteúdo recomendado

[Elementos compostos](composite_elements.md)
