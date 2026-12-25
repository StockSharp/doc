# Linguagens de programação

O [guia do editor e depurador](using_code/editor.md) mostra como executar uma estratégia passo a passo com dados históricos e inspecionar as variáveis.

O [Designer](../../designer.md) suporta três linguagens de programação para criar estratégias de negociação:

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md) 
- [Python](using_code/python.md)

Estão disponíveis exemplos extensos de estratégias em C# e Python na [pasta AlgoTrading API](https://github.com/StockSharp/AlgoTrading/tree/main/API). Todos funcionam com o [Designer](../../designer.md).

## C#

C# é a principal linguagem para desenvolver estratégias de negociação. Todos os componentes, exemplos e código principal são escritos em C#. C# fornece acesso completo a toda a arquitetura da plataforma [S#](../../api.md).

## F#

F# é uma linguagem de programação funcional da Microsoft. As estratégias de negociação em F# têm acesso completo a todas as capacidades da API e podem ser usadas tanto para testes como para negociação ao vivo.

## Python 

A integração com Python permite escrever estratégias de negociação usando a linguagem de programação Python, facilitando o trabalho dos programadores Python com a plataforma.

## Alimente vários blocos a partir de uma fonte de vela

Em cada linguagem você pode criar seu próprio elemento, compilá-lo e conectá-lo à saída **Velas** no diagrama. Escolha um exemplo com base na tarefa.

- [C#](using_code/csharp/creating_your_own_cube.md) — direcionar o valor para um dos dois saídas e verificar diferentes limiares em duas instâncias.
- [F#](using_code/fsharp/creating_your_own_cube.md) — passe o tamanho do corpo da vela apenas na condição de cumprimento.
- [Python](using_code/python/creating_your_own_cube.md) — obtenha o preço de fechamento e verifique-o no depurador.

Antes de começar, verifique o tipo de entrada. Para calcular o corpo da vela, o bloco exige ambos os preços, portanto, conecte uma vela completa a ele.
