# Exportação

O Designer permite exportar qualquer tipo de dados: estratégias, blocos e indicadores. Existem várias formas de exportar:

- No painel **Esquemas**, clique com o botão direito do rato na estratégia, bloco ou indicador. No menu que aparece, selecione **Exportar**.
- No separador **Geral**, prima o botão **Exportar**:

![Designer Exportar estratégias 00](../../../images/designer-export-strategies-00.png)

Depois de premir **Exportar**, dependendo do tipo de conteúdo, será apresentada uma janela:

- para um [esquema](../strategies/using_visual_designer.md):

  ![Designer Exportar estratégias 01](../../../images/designer-export-strategies-01.png)

  - esquema - exportar o esquema tal como está. O modo **Independente** é necessário para esquemas que usam elementos ou indicadores próprios. Neste caso, todos os elementos internos serão exportados dentro do diagrama da estratégia.
  - código - converter o esquema em código C#.
  - DLL - compilar o diagrama em uma DLL. O código compilado será salvo no arquivo.

- para [código](../strategies/using_code.md):

  ![Designer Exportar estratégias 02](../../../images/designer-export-strategies-02.png)

  - esquema - exportar o código como um ficheiro JSON, que incluirá tanto o próprio código como as referências necessárias para compilar esse código.
  - código - exportar o código tal como está.
  - DLL - compilar o código em uma DLL. O código compilado será salvo no arquivo.

- para uma [dll](../strategies/using_dll.md), será apresentada uma janela de seleção de ficheiro.

## Como mover um diagrama para um perfil limpo

Se o bloco não estiver disponível em outro computador, selecione **Diagrama** e habilite **Independente**. Sem essa caixa de seleção, o diagrama pode referenciar um elemento que existe apenas no perfil original. É conveniente verificar o arquivo via [importação](import.md) em um perfil separado. A árvore deverá exibir tanto a estratégia quanto o elemento personalizado. Para teste histórico, selecione separadamente o instrumento e o armazenamento de histórico.

Ao migrar para o Shell, verifique os parâmetros após a reabertura. Compare as primeiras execuções com base no tempo, direção, preço e volume. Um exemplo desse tipo de verificação é fornecido na seção [diagrama do Designer no Shell](../../shell/run_strategies_from_designer.md).

## Como verificar o resultado da exportação

Salve três versões de uma configuração. **Diagrama** é necessário para edição posterior dos blocos, **Código** — para trabalhar com o texto do programa, **DLL** — para carregar um tipo pré-construído. Verifique o diagrama com elementos personalizados usando a caixa de seleção **Independente** em um perfil separado.

Compare o diagrama original com a fonte compilada e a biblioteca carregada. O teste utilizou a história do `BTCUSDT@BNBFT` entre março 1 e o início de 4 de março de 2024. Com configurações idênticas do emulador e comissão nula, cada execução gerou 19 execuções, uma posição final de +1 e um resultado de 375,70. Compare o lado, o preço e a quantidade de cada execução. Se você alterar o tamanho do tick, a comissão ou as regras de execução, repita a execução de referência.

![Exportação do esquema como código-fonte](../../../images/designer-scheme-export.png)

## Consulte também

[Executar estratégias fora do Designer](../live_execution/running_strategies_outside_of_designer.md)
