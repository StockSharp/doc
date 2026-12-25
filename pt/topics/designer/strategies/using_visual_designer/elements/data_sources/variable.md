# Variável

![Captura de ecrã de Variável](../../../../../../images/designer-variable-00.png)

O cubo é usado para armazenar valores e passar o valor previamente armazenado mais adiante na cadeia de elementos.

### Conectores de entrada

- **Quaisquer dados** – o valor do tipo selecionado, que será armazenado em vez do valor predefinido.
- **Acionador** – o sinal (qualquer valor exceto `False`) que determina o momento em que é necessário passar o valor armazenado através do conector de saída.

### Conectores de saída

- **Quaisquer dados** – o valor do tipo selecionado dos dados passados.

### Parâmetros

- **Tipo de dados** - o tipo dos dados armazenados na variável; o tipo dos parâmetros de entrada e saída depende do tipo de dados selecionado.
- **Valor** - o valor predefinido armazenado na variável. Este valor é usado se não forem recebidos outros valores na entrada do elemento.
- **Acionar ao iniciar** - quando a caixa de seleção está selecionada, o valor será passado quando a estratégia for iniciada.

Se o tipo de dados **Instrumento** ou **Carteira** estiver selecionado, o valor predefinido pode estar em falta. Neste caso, se a opção **Parâmetros** estiver definida nas propriedades, quando a estratégia for executada, estes dados serão retirados das propriedades correspondentes da estratégia.

## Um volume para múltiplas ordens

Conecte uma variável numérica às entradas de volume dos dois lados de negociação. Defina o valor inicial em 1 e exporte o parâmetro para as propriedades da estratégia. Em um teste histórico separado, altere o volume da instância para 3. Compare as transações e a posição final. No teste de exemplo, a posição passou de +1 para +3, enquanto o valor inicial no diagrama permaneceu em 1.

![Variável de volume disponível nas configurações da estratégia](../../../../../../images/designer-volume-parameter.png)

## Conteúdo recomendado

[Indexador](../converters/indexer.md)
