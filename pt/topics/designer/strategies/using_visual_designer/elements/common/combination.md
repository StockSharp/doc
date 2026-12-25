# Combinação

![Captura de ecrã de Combinação](../../../../../../images/designer-association-00.png)

O cubo é usado para combinar dados do mesmo tipo provenientes de diferentes cubos num único parâmetro de saída para passar a outro elemento, ou para dividir os dados recebidos por vários elementos.

## Conectores de entrada

- **Quaisquer dados** - especifica o tipo de dados recebidos e passados.

## Conectores de saída

- **Quaisquer dados** - especifica o tipo de dados recebidos e passados.

## Parâmetros

- **Tipo** - especifica o tipo de dados recebidos e passados.

## Quando são necessários entradas diferentes?

Para o fluxo geral, defina o tipo **Valor do indicador** e conecte ambas as médias a uma única entrada. Cada valor recebido gerará um evento separado. Se for necessário comparar duas linhas, envie-as para entradas separadas [Comparação](comparison.md). Se os valores precisarem ser alinhados pelo tempo, use [Sincronização](sync.md).

## Conteúdo recomendado

[Comparação](comparison.md)
