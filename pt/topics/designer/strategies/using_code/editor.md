# Editor de código e depurador

Por que a estratégia não abriu uma posição em determinada vela? No Designer para desktop (Avalonia), você pode pausar um teste histórico local e conferir os valores dos indicadores no momento da decisão. O depurador aceita estratégias em C#, F# e Python.

## Verificar um sinal de médias móveis

1. Em **Teste histórico**, abra o exemplo `SmaStrategy` em C#. Por padrão, a média curta usa 30 velas e a longa usa 80.

2. Nas configurações do teste, selecione o armazenamento local, o formato dos dados, um instrumento e um período com histórico. Confira o intervalo em `CandleType`. O padrão é de um minuto.

3. Localize o método `OnProcess` no código. Coloque o cursor na linha abaixo e pressione **F9** ou clique na margem à esquerda do número da linha.

   ```csharp
   var isShortLessThenLong = shortValue < longValue;
   ```

4. Clique no editor e pressione **F5**. Ao processar uma vela fechada, a execução pausa antes da comparação. A pilha de chamadas e as variáveis locais aparecem à direita.

5. Selecione `shortValue < longValue` e pressione **Ctrl+Alt+Q** para ver o resultado na lista de inspeção. Adicione `shortValue` e `longValue` separadamente para ver as duas médias. Pressione **Enter** após digitar cada expressão.

6. Pressione **F10**. A variável `isShortLessThenLong` agora contém o resultado. Pressione **F5** para continuar até a próxima parada.

O resultado `true` indica que a média curta está abaixo da longa. O sinal depende de o resultado ter mudado desde a vela anterior. Na primeira chamada, a estratégia apenas guarda o valor. Se ele continuar igual, essa regra não gera uma nova ordem.

## Pausar apenas nas velas de interesse

Pressione **Shift+F9** na linha da comparação e digite `shortValue < longValue`. A execução só vai parar quando a média curta estiver abaixo da longa. Para localizar o cruzamento, coloque um ponto de interrupção na linha que calcula `direction` dentro de `else if (_isShortLessThenLong != isShortLessThenLong)`.

Experimente com velas de um minuto de `BTCUSDT@BNBFT` de 1 a 4 de março de 2024. Em uma das velas, obtivemos `61509.01` em `shortValue` e `61512.90875` em `longValue`. Passe o mouse sobre `<` para ver `true`.

![Pausa na comparação com as duas médias e o resultado da expressão](../../../../images/designer-watch-sma-expression.png)

![Designer em pausa na comparação, com as duas médias e o resultado na lista de inspeção.](../../../../images/designer-code-debugger.png)

A aba **Inspeção** mostra o valor e o tipo de cada expressão. Quando um valor muda, a linha fica em destaque. Passe o ponteiro sobre o novo valor para ver o anterior.

Clique duas vezes em uma linha de **Variáveis locais** para adicioná-la à **Inspeção**. Na lista, pressione **F2** para editar a expressão, **Ctrl+C** para copiar o valor ou **Delete** para remover a linha.

Pressione **F5** para ir até a linha que calcula `direction`. Pressione **F10** e confira se `direction` passou a valer `Sell`.

Um círculo vermelho indica um ponto de interrupção. Um ponto branco no centro indica uma condição. Se o círculo ficar vazio durante a depuração, o depurador não conseguiu associá-lo a código executável. Mova-o de um comentário ou linha vazia para uma instrução. Pressione **F9** de novo para removê-lo.

## Atalhos do depurador

Clique primeiro no editor. Se outro painel do Designer estiver em foco, **F5** pode iniciar um teste normal. Durante a depuração, o código fica disponível apenas para leitura.

| Atalho | Ação |
| --- | --- |
| **F9** | Adicionar ou remover um ponto de interrupção |
| **Shift+F9** | Definir a condição de parada |
| **Ctrl+Alt+Q** | Abrir a lista de inspeção e adicionar a expressão selecionada |
| **F5** | Iniciar ou continuar até a próxima parada |
| **F10** | Executar a chamada sem entrar no método |
| **F11** | Entrar no método chamado |
| **Shift+F11** | Sair do método atual |
| **Shift+F5** | Parar a depuração |
| **Ctrl+Shift+F5** | Reiniciar a depuração |

## Edição de código

| Atalho | Ação |
| --- | --- |
| **Ctrl+G** | Ir para uma linha pelo número |
| **Ctrl+Space** | Exibir sugestões de preenchimento |
| **Ctrl+Shift+Space** | Mostrar os parâmetros da chamada |
| **F12 / Ctrl+clique** | Ir para a definição |
| **Shift+F12** | Localizar referências |
| **F2** | Visualizar a alteração do nome de um símbolo |
| **Ctrl+.** | Mostrar correções rápidas |
| **Shift+Alt+F** | Formatar o documento |
| **Ctrl+Shift+P** | Abrir a paleta de comandos |
| **Ctrl+roda do mouse** | Alterar o tamanho da fonte |
| **Ctrl+0** | Restaurar o tamanho da fonte |

Em C#, digite `foreach` e pressione **Tab** duas vezes para inserir um laço. Use **Tab** para avançar pelos campos. A chave `}` formata o bloco. As sugestões e correções disponíveis dependem da linguagem.

## Se a execução não parar

Consulte a **Lista de erros**. Clique duas vezes em um erro para ir à linha correspondente. Verifique se o teste é local, se a data final é posterior à inicial e se o instrumento tem histórico do tipo escolhido. Coloque um ponto na primeira instrução de `OnStarted2`. Se o depurador parar ali, mas `OnProcess` não for chamado, confira a assinatura de velas e as datas.

[Depurar uma estratégia no Shell](../../../shell/create_strategy.md)
