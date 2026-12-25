# Lista de instrumentos

Para algumas fontes, é possível configurar o descarregamento dos instrumentos necessários.

Vejamos um exemplo de descarregamento de instrumentos a partir da fonte **ByBit**:

1. Clique em **Baixar instrumentos**. Por predefinição, está assinalada a opção **Todos**: serão descarregados todos os instrumentos da fonte.![Hydra seleção de instrumentos](../../../images/hydra-choose-security.png)
2. Desmarque **Todos** e assinale **Condições extras**. Depois disso, será aberta uma lista de definições avançadas para o instrumento descarregado; a opção **Comum** volta à lista resumida.![Hydra seleção de instrumentos 00](../../../images/hydra-choose-security-00.png)
3. É necessário descarregar os instrumentos cujo código contém BTC. Para isso, indicamos BTC no campo **Código** e clicamos em **OK**.![Hydra seleção de instrumentos 01](../../../images/hydra-choose-security-01.png)

   Depois disso, o programa [Hydra](../../hydra.md) descarregará todos os instrumentos que correspondam aos parâmetros especificados e informará quantos deles são novos. ![Hydra seleção de instrumentos 02](../../../images/hydra-choose-security-02.png)![Hydra seleção de instrumentos 03](../../../images/hydra-choose-security-03.png)

A definição permite ao utilizador selecionar vários parâmetros para o instrumento descarregado. 

Assim, por exemplo, o utilizador pode selecionar:

- **Passo de preço e volume**
- **Volumes mínimo e máximo**
- **ID externo** ![Hydra seleção de instrumentos 04](../../../images/hydra-choose-security-04.png)
- Para opções, permite definir o **Ativo subjacente** e o **Tipo de ativo** (tipo do instrumento subjacente). ![Hydra seleção de instrumentos 05](../../../images/hydra-choose-security-05.png)

## Como selecionar uma paridade no mercado desejado

No seletor de instrumento, a tabela da esquerda mostra os instrumentos disponíveis e a tabela da direita contém sua seleção para esta tarefa. Digite um símbolo acima da tabela da esquerda para filtrar o catálogo local. A caixa de seleção **Only** com o nome da fonte limita a lista ainda mais. Se não houver correspondências, desmarque a caixa de seleção e verifique a bolsa.

1. Se o instrumento ainda não está na lista de referência, clique em **Baixar**. Para solicitar um código específico, desmarque **Todos** e defina uma condição de busca na fonte.
2. Após a busca ser concluída, compare **Código**, **Mercado** e **Tipo**. No exemplo da Binance, o código coincide entre o par spot `BTCUSDT@BNB` e o par de futuros `BTCUSDT@BNBFT`.
3. Mova a linha necessária para a direita usando a seta direita. Verifique a tabela à direita e clique em **OK**. Atualizar o livro de referência não adiciona automaticamente o instrumento à tarefa.

![Par BTCUSDT do mercado à vista BNB selecionado à direita](../../../images/hydra-pick-one-market.png)

Após retornar à tarefa, especifique o tipo de dado e o período da linha adicionada. Quando múltiplas linhas são selecionadas, os parâmetros são aplicados a todas elas imediatamente.

**Veja o [tutorial em vídeo](../videos/instruments_downloading.md)**
