# Correspondência instrumentos-ligações

O mesmo instrumento pode ter nomes diferentes em diferentes sistemas de negociação. É possível corresponder o instrumento e as ligações através das quais este instrumento será negociado, e especificar como é identificado no sistema de negociação externo.

Isto permite organizar os dados recebidos e simplificar o armazenamento. Na prática, todos os dados recebidos de várias fontes serão consolidados num único local, não pelo nome da fonte, mas pelo nome do instrumento.

Isto também é útil ao negociar o mesmo instrumento em diferentes mercados de negociação ou através de diferentes ligações (ou brokers). Além disso, permite obter dados de uma ligação e efetuar transações através de outra ligação.

Para corresponder instrumentos e ligações, deve:

1. Abra **Instrumentos** na barra de ferramentas. No painel de instrumentos, clique em **Mapeamentos**.

   ![Mapeamentos no painel de instrumentos](../../../images/hydra_security_mappings_open.png)

2. Selecione o adaptador na lista, por exemplo **ByBit**.

   ![Seleção de adaptador para o mapeamento de instrumentos](../../../images/hydra_security_mappings_selector.png)

3. Clique em **+**. Introduza o identificador StockSharp em **Código do instrumento** e **Código do mercado**. Em **Código no adaptador** e **Código do mercado no adaptador**, indique o identificador da ligação selecionada. O exemplo mapeia `BTC-USD@CRYPTO` para `BTCUSDT@BBITLIN` na ByBit.
4. Clique em **Salvar**. Repita o procedimento para cada ligação que necessite de um mapeamento.

   ![Mapeamento de instrumento para a ByBit](../../../images/hydra_security_mappings_example.png)

Para os mapeamentos do **Servidor Hydra**, abra **Dados de mercado** → **Instrumentos e conexões**.

![Mapeamentos de instrumentos para o Servidor Hydra](../../../images/designer_security_mapping_01_00.png)
