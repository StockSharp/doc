# Importação

O Designer permite importar qualquer tipo de dados: estratégias, blocos e indicadores. Existem várias formas de importar:

- No painel **Esquemas**, clique com o botão direito do rato na pasta de estratégias e, no menu que aparece, selecione **Importar**.
- No separador **Geral**, prima o botão **Importar** e, no menu que aparece, selecione **Estratégia**, **Elemento próprio** ou **Indicador**:

![Designer Importar estratégias 00](../../../images/designer-import-strategies-00.png)

Quando os nomes coincidirem, o Designer sugerirá a seleção de uma ação.

![Designer Importar estratégias 01](../../../images/designer-import-strategies-01.png)

## Reimportar o mesmo diagrama

Para preservar ambas as opções, selecione **Adicionar**. No campo agora disponível, especifique um nome diferente e confirme a importação. Use **Substituir** quando precisar substituir uma opção existente.

Verifique a árvore **Esquemas**. Por exemplo, após reimportar um esquema independente com um bloco personalizado, apareceram duas estratégias e um bloco comum. Tenha isso em mente antes de editar seu código-fonte.

Abra ambos os diagramas e verifique a conexão com a entrada do bloco. Defina um ponto de interrupção na saída e execute um teste histórico. Se a estratégia carregar sem produzir nenhum valor, verifique o instrumento, a faixa de datas e o caminho dos dados históricos.
