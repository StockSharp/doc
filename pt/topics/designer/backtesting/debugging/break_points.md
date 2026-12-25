# Pontos de interrupção

Para adicionar um ponto de interrupção, selecione o cubo e clique no botão ![Designer controlo de depuração 01](../../../../images/designer-debug-01.png)**Adicionar ponto de interrupção**. Os pontos de interrupção são assinalados com um círculo vermelho:

![Designer ponto de paragem 00](../../../../images/designer-debug-break-points-00.png)

Quando o ponto de interrupção é acionado num elemento, o respetivo fundo muda para vermelho-claro.
O elemento é automaticamente destacado e o painel **Parâmetros de elemento** apresenta as suas propriedades e os valores dos parâmetros de entrada e de saída.
Se apontar com o rato para o parâmetro de entrada ou saída, aparece uma dica com o valor do parâmetro.

![Designer ponto de paragem 01](../../../../images/designer-debug-break-points-01.png)

Os pontos de interrupção podem ser adicionados tanto antes de iniciar o processo de teste como durante o teste da estratégia no histórico.

Se clicar no botão ![Designer controlo de depuração 01](../../../../images/designer-debug-01.png)**Pontos de interrupção**, aparecerá uma janela na qual serão apresentados todos os pontos de interrupção. Para cada um deles, pode ser definida uma condição adicional de acionamento. Por exemplo, pode definir o valor **Verdadeiro** para o sinal lógico. Neste caso, o ponto de interrupção só irá parar se o valor do sinal for **Verdadeiro**.

![Designer ponto de paragem 02](../../../../images/designer-stopping-point-02.png)

## Quebra em um conector de saída

Clique com o botão direito no conector de saída pequeno à direita do **Velas** bloco. Adicione um ponto de interrupção e verifique o nome do bloco e o nome de saída na lista. Um marcador vermelho indica o ponto de interrupção. Durante o teste histórico, o bloco destacado mostra o passo atual.

![Saída da vela antes do cálculo das duas médias](../../../../images/designer-candle-output-breakpoint.png)

Para uma saída numérica, abra as propriedades do ponto e defina os limites. Valores mínimos e máximos iguais permitem esperar por um único valor. Esses limites definem a condição de parada do depurador. Os parâmetros do bloco são alterados separadamente.

## Pare em um conector específico

Clique com o botão direito no conector de entrada ou saída que deseja inspecionar. Isso permite distinguir o momento em que o bloco recebe sua entrada do momento em que envia o resultado. Execute até o ponto de interrupção, depois escolha **Continuar** para aguardar o próximo evento. Clique novamente com o botão direito no mesmo conector para remover apenas esse ponto de interrupção. Os outros marcadores devem permanecer no lugar.

## Conteúdo recomendado

[Execução passo a passo](step_by_step_execution.md)
