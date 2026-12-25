# Força bruta

Para mudar para o modo de otimização de estratégia, no separador **Backtest** abra a lista pendente **Abrir** e selecione **Otimização**. O exemplo de otimização será considerado usando a estratégia SMA criada [a partir de cubos](../strategies/using_visual_designer/first_strategy.md).

![Designer Otimização 00](../../../images/designer-optimization-00.png)

Será aberto no espaço de trabalho um separador chamado Otimização + 'Nome da estratégia'. O separador **Otimização** está dividido em duas áreas: à esquerda, o que e como otimizar; à direita, o resultado da otimização:

![Designer Otimização 02](../../../images/designer-optimization-02.png)

- No canto superior esquerdo está **Modo**: **Força bruta** ou **Genético**. Por baixo há separadores: **Parâmetros**, com os parâmetros da estratégia que são [iterados](optimization_parameters.md); **Genético**, com as definições da [Genética](genetic.md); **Configurações**, com as definições da emulação e do próprio otimizador, por exemplo, quantas execuções são feitas em simultâneo (**Paralelo**) e quantas iterações são permitidas (**Iterações**).
- À direita está **Progresso**: quanto tempo passou, quanto falta aproximadamente e quantas iterações foram concluídas das planeadas. Por baixo estão o separador **Tabela**, em que cada linha é o resultado do teste da estratégia com parâmetros únicos, e o separador **Gráfico**, que mostra os resultados sob a forma de [gráfico 3D](3d_chart.md).

O exemplo testa dois valores para cada um dos dois períodos da SMA. O painel de progresso apresenta as iterações concluídas e o tempo restante estimado. A tabela de resultados contém uma linha por combinação.

![Designer Otimização 03](../../../images/designer-optimization-03.png)

## Tabela de parâmetros e botões do painel

Na tabela de parâmetros, cada linha mostra quantos valores é gerado dado o especificado **De**, **Até** e **Passo** (coluna **Contagem**), e o que está errado com a linha (coluna **Erro**) — por exemplo, um passo nulo. Abaixo da tabela, mostra quantos testes históricos serão gerados com a combinação completa de parâmetros e o primeiro erro, se houver.

Os botões **Iniciar**, **Parar** e **Redefinir** estão diretamente no painel do otimizador e, por baixo deles, está a barra de progresso da execução atual. Na tabela de resultados existe uma coluna **Instrumento**, com o instrumento em que a execução foi feita.

![Designer Otimização 04](../../../images/designer-optimization-04.png)

## Verificando nove combinações

Habilite os períodos de média móvel rápida e lenta. Defina os valores para 5, 10, 15 e 20, 25, 30, respectivamente. Isso resulta em 3 × 3 = 9 pares. Deixe todos os outros parâmetros, instrumento e histórico inalterados.

Após a conclusão, ordene a tabela por lucro líquido. Repita uma linha como um teste histórico regular. Para `SBER@MICEX` em 1 de abril de 2025, com períodos 15 e 30, foi feita a compra no preço de 305,28. O preço final de 305,64 com posição de +1 gera 0,36. O máximo de 0,51 refere-se a outro momento.

![Curvas de lucro para combinações de dois períodos](../../../images/designer-optimization-results.png)

## Consulte também

[Exemplo de testes históricos](../backtesting/getting_started.md)
