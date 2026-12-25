# Depure uma DLL no Visual Studio e no Visual Studio Code

O Visual Studio fornece um mecanismo para anexar a processos em execução usando o depurador do Visual Studio. O depurador do Visual Studio é descrito com mais detalhe na documentação [Anexar a processos em execução](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022). O processo de depuração será demonstrado usando o exemplo de uma estratégia adicionada na secção [Usar DLL](../using_dll.md).

1. Para anexar a um processo e iniciar a depuração de uma estratégia DLL, esta tem de ser carregada em memória. A DLL é carregada em memória depois de [adicionar a estratégia](../using_dll.md). Assim que a DLL estiver carregada em memória, pode anexar ao processo.

![Designer criação de estratégia DLL 01](../../../../images/designer-creation-strategy-dll-01.png)

2. No Visual Studio, selecione **Depurar -> Anexar ao processo**.

![Designer Depuração de um cubo DLL com Visual Studio 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. Na caixa de diálogo **Anexar ao processo**, encontre o processo **Designer.exe** na lista **Processos disponíveis** ao qual pretende anexar.

![Designer Depuração de um cubo DLL com Visual Studio 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

Se o processo estiver em execução com outra conta de utilizador, tem de marcar a caixa **Mostrar processos de todos os utilizadores**.

4. É importante que a janela **Anexar a** especifique o tipo de código que tem de ser depurado. O parâmetro predefinido **Automático** tenta determinar o tipo de código a depurar, mas nem sempre identifica corretamente o tipo de código. Para definir manualmente o tipo de código, tem de executar os seguintes passos.

- No campo **Anexar a**, clique em **Selecionar**.
- Na caixa de diálogo **Selecionar tipo de código**, clique no botão **Depurar estes tipos de código** e selecione os tipos para depuração.
- Clique em OK.

![Designer Depuração de um cubo DLL com Visual Studio 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. Clique no botão **Anexar**.

6. No Visual Studio, defina pontos de interrupção no código. Se os pontos de interrupção estiverem vermelhos e preenchidos a vermelho ![Designer Depuração de um cubo DLL com Visual Studio 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png) (e o Studio estiver em modo de depuração), isso significa que foi carregada a versão exata da DLL. Se os pontos de interrupção estiverem vermelhos e preenchidos a branco ![Designer Depuração de um cubo DLL com Visual Studio 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png) (e o Studio estiver em modo de depuração), isso significa que foi carregada a versão errada da DLL.

7. No exemplo, o ponto de interrupção é definido na primeira linha do método **public void ProcessCandle(Candle candle)**. Quando a estratégia é executada no [Designer](../../../designer.md), assim que os valores das velas começarem a ser passados para a DLL, o Visual Studio irá parar no ponto de interrupção. A partir daí, pode acompanhar a execução do código:

![Designer Depuração de um cubo DLL com Visual Studio 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING]
> Quando o código está parado no depurador, todos os processos dentro do programa **Designer** ficam suspensos. Se o programa estiver ligado a negociação real, então, no caso de uma paragem longa no depurador, ocorrerão perdas de ligação.

## Anexar do Visual Studio Code

Compile a biblioteca com símbolos de depuração. Abra o código-fonte dessa compilação e coloque o arquivo `.pdb` correspondente ao lado da DLL. No Designer, carregue [a estratégia da biblioteca](../using_dll.md). No editor, escolha a configuração para anexar o depurador de código gerenciado e informe o ID do processo do Designer em execução.

1. Defina um ponto de interrupção na linha executável dentro do manipulador do livro de ofertas e conecte ao processo. Verifique se o depurador carregou os símbolos.
2. Execute um teste histórico local. Em pausa, verifique `book.Bids[0]` e `book.Asks[0]`. No exemplo do primeiro screenshot, os preços são 305,23 e 305,25.
3. Passe pela linha com **F10**, pressione **F5** e compare a próxima captura. Remova o ponto de interrupção e continue a execução antes de desligar.

Para esta configuração do `netcoredbg` no Windows, utilize apenas letras latinas e dígitos nos nomes dos caminhos que levam ao executável do depurador. Se um ponto de interrupção permanecer inativo, verifique primeiro o processo, o caminho do DLL e o arquivo de símbolo correspondente.

![Melhores ofertas de compra e venda no ponto de interrupção](../../../../images/designer-debugger-depth.png)

## Ver Também

[Exportação de estratégias](../../export_import/export.md)
