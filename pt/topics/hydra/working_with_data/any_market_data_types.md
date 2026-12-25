# Quaisquer tipos de dados de mercado

O [Hydra](../../hydra.md) permite utilizar tipos de dados alternativos para obter vários tipos de dados de mercado.

Isto é necessário se a origem não permitir descarregar os dados de mercado necessários. Assim, por exemplo, podem ser usados vários tipos de dados de mercado ao mesmo tempo para construir o **Livro de ordens**.

IMPORTANTE\! O **Livro de ordens** pode ser construído a partir do **Registo de ordens** ou de **Level 1**, desde que estes tipos de dados contenham os melhores preços.

A partir de **Level 1** obtém-se um livro de ordens só com os melhores preços: uma linha para a compra e outra para a venda. O livro de ordens com toda a profundidade selecionada constrói-se a partir do **Registo de ordens**, que contém cada ordem registada, cancelada e executada.

Tenha em conta que os valores de **Level 1** podem ser descarregados de qualquer origem que forneça dados de mercado em tempo real. **Level 1** também pode ser recebido por [conversão](../tasks/converter.md) a partir do **Livro de ordens**.

Para o construir, é necessário:

1. Selecionar o período e o instrumento para os quais pretende obter dados de mercado.![Hydra construir o livro de ordens a partir do registo de ordens](../../../images/hydra-level-1-build-depth-data.png)
2. Selecionar o campo **Construir a partir de** e escolher o tipo de dados necessário![Hydra tipo de construção de dados](../../../images/hydra-type-build-data.png)

   IMPORTANTE\! Se **Livro de ordens, Registo de ordens, Level 1** forem selecionados como origem para construir uma vela, aparece uma seleção de parâmetros adicionais.![Hydra propriedades estendidas de construção de dados](../../../images/hydra-ext-proper-build-data.png)
3. Depois de definir os parâmetros, clique no botão ![Captura de ecrã de Quaisquer tipos de dados de mercado](../../../images/hydra-candles.png).![Hydra resultado da construção do livro de ordens a partir do registo de ordens](../../../images/hydra-level-1-build-depth-data-result.png)

Para construir **Velas**, também está disponível a opção de construir velas de um período maior a partir de velas de um período menor.

Por exemplo, se existirem velas com um período de 1 minuto, pode construir velas com um período de 5 minutos a partir delas, selecionando o tipo adequado na linha **Construir a partir de**.

**Veja o [tutorial em vídeo](../videos/building_order_books.md)**

## Por que a profundidade do livro de ofertas difere?

Compare o mesmo instante nas três opções de **Construir a partir de**. Os dados gravados do livro mostram os níveis salvos. Se usar apenas os melhores preços do Level 1, verá a melhor compra e a melhor venda. Ao usar o registro de ordens, o resultado depende da sequência de registros, execuções e cancelamentos.

Após alterar a fonte, pressione **Procurar** novamente. Compare a melhor oferta antes da execução da ordem e após ela. Se não houver volume neste nível, o melhor preço deverá ser o próximo preço disponível. Para verificação, salve o horário do retrato e o método de construção.
