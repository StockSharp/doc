# Depuração

Para estratégias em C#, F# e Python, consulte [Depuração do código-fonte](../strategies/using_code/editor.md). As instruções a seguir tratam de estratégias visuais.

Durante o processo de teste de uma estratégia, muitas vezes torna-se necessário verificar que dados entram na entrada de um determinado cubo ou são passados na sua saída. Para isso, o [Designer](../../designer.md) inclui o **Depurador**.

![Designer controlo de depuração 00](../../../images/designer-debug-00.png)

Os botões do depurador estão localizados na barra de ferramentas do diagrama, acima da área de desenho. A maioria deles possui as seguintes teclas: **F9** — adicionar um ponto de interrupção, **F10** — avançar para o próximo elemento, **F11** — entrar em um elemento composto, **Shift+F11** — sair de um elemento composto. Um ponto de interrupção em um conector é definido e removido clicando com o botão direito no conector. Para continuar após uma pausa, use o comando **Continuar** (**F5**) na aba **Teste histórico**.

Botões do depurador:

- ![Designer controlo de depuração 01](../../../images/designer-debug-01.png)**Adicionar ponto de interrupção** – para adicionar um ponto de interrupção ao elemento selecionado. Os elementos aos quais é adicionado um ponto de interrupção ficam destacados com uma margem vermelha.
- ![Designer controlo de depuração 02](../../../images/designer-debug-02.png)**Eliminar ponto de interrupção** – para eliminar um ponto de interrupção.
- ![Designer controlo de depuração 03](../../../images/designer-debug-03.png)**Próximo elemento** – quando o ponto de interrupção é acionado, avança para o elemento seguinte do esquema.
- **Passo para saída** – quando o ponto de interrupção é acionado, avança para a saída do elemento atual; é usado para verificar os valores passados na saída do elemento.
- ![Designer controlo de depuração 04](../../../images/designer-debug-04.png)**Entrar** – quando o ponto de interrupção é acionado, entra no elemento composto. Abre automaticamente o esquema do elemento composto e para no elemento ao qual os dados são transmitidos primeiro.
- ![Designer controlo de depuração 05](../../../images/designer-debug-05.png)**Sair** – quando o ponto de interrupção é acionado e se encontra dentro do elemento composto, sai um nível acima para onde o elemento composto aberto é usado.
- ![Designer debugging 06](../../../images/designer-debug-06.png) **Continuar** – continua a execução até que o próximo ponto de interrupção seja atingido. Até que o teste histórico comece, **Iniciar** é exibido em seu lugar.

## Encontre a ramificação incorreta

Comece no output do bloco de vela. Verifique a marcação de tempo e o instrumento. Inspeccione ambos os inputs do bloco de comparação, anote os valores superior e inferior e calcule o resultado à mão. Se a condição ativar na direção oposta, verifique a ordem das conexões.

Pausar o cálculo, corrigir a ramificação e reiniciar o mesmo intervalo. O comando **Continuar** após uma pausa preserva os dados acumulados do teste histórico atual.

![Valor da vela em um ponto de interrupção do esquema](../../../images/designer-debug-socket.png)

## Conteúdo recomendado

[Pontos de interrupção](debugging/break_points.md)
