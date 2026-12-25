# Parâmetros de otimização

A otimização é realizada sobre parâmetros da estratégia que tenham os seguintes tipos:

- Numéricos (inteiros e fracionários)
- instrumento e tipo de dados da lista selecionada
- Tempo ([TimeSpan](xref:System.TimeSpan))
- Valor booleano (Verdadeiro-Falso)
- Valor [Unit](../../api/strategies/unit_type.md)

Por predefinição, todos os parâmetros com estes tipos aparecem na [tabela de parâmetros do otimizador](brute_force.md). Para excluir um parâmetro da otimização:

- No caso de um [diagrama](../strategies/using_visual_designer.md), selecione o bloco desejado, abra suas propriedades, alterne para **Configurações avançadas** e desmarque a opção **Parâmetros**:

![Designer Otimização 01](../../../images/designer-optimization-01.png)

- No caso de [código](../strategies/using_code.md), é necessário escrever código ao definir um parâmetro e alterar a propriedade [CanOptimize](xref:StockSharp.Algo.Strategies.IStrategyParam.CanOptimize):

```cs
_long = this.Param(nameof(Long), 80);
_short = this.Param(nameof(Short), 20);

// desativar o parâmetro para otimização
_long.CanOptimize = false;
```

Depois de alterar os parâmetros de otimização disponíveis, reabra o [painel de otimização](brute_force.md).

## Defina os valores a serem testados

Habilite apenas as linhas necessárias. Para o período, defina **De**, **Até** e **Passo**. Para o instrumento ou tipo de dado, selecione os valores na lista. Se as limitações numéricas forem iguais, o parâmetro permanece fixo e deve ser incluído em cada execução.

Para a faixa de 20 a 30 com passo de 4, os valores obtidos são 20, 24 e 28. O valor 30 é automaticamente excluído. Corrija a linha antes da execução quando o passo for zero. Verifique o número de opções em cada linha em relação [ao número total de testes históricos](brute_force.md).

![Intervalos de períodos e passo das duas médias móveis](../../../images/designer-parameter-range.png)
