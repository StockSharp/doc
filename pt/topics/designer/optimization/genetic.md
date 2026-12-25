# Genética

O **Designer** suporta otimização tanto pelo [método de força bruta](brute_force.md) como com base em algoritmos genéticos. A otimização genética acelera significativamente o processo de procura dos parâmetros ótimos.

Para ativar a otimização **Genética**, é necessário:

- mudar o modo:

  ![Genética 00](../../../images/designer-optimization-genetic-00.png)

- definir os parâmetros de otimização:

  ![Genética 01](../../../images/designer-optimization-genetic-01.png)

- como função objetivo (Fitness), pode especificar uma fórmula alargada:

  ![Genética 02](../../../images/designer-optimization-genetic-02.png)

  Por exemplo, efetuar cálculos não apenas por **Lucro**, mas também em relação ao seu **Drawdown máximo**. As funções matemáticas disponíveis são semelhantes às do bloco [Fórmula](../strategies/using_visual_designer/elements/common/formula.md).

> [!TIP]
> A otimização através de genética não é determinística. Por isso, é impossível determinar o número exato de iterações e, consequentemente, o tempo total necessário, ao contrário da [procura por força bruta](brute_force.md).

## Comparação com busca exaustiva

Para os mesmos nove pares, atribua uma classificação como lucro líquido após deduzir o drawdown máximo absoluto. Para os pares 10 e 30, um resultado de 0,16 com um drawdown de 0,25 resulta em uma classificação de −0,09. Ao comparar dois testes históricos, avalie ambas as coordenadas do par.

A busca avalia parte das combinações. Nenhuma das duas execuções de exemplo incluiu o par 15 e 30, embora ele tenha obtido o maior lucro líquido na [busca exaustiva](brute_force.md). Em uma grade pequena, teste todas as combinações. Reserve um período separado para validar os resultados em outras datas.

![Parâmetros da busca genética e expressão de aptidão](../../../images/designer-genetic-score.png)
