# Concatenação de strings

![Captura de ecrã de Concatenação de strings](../../../../../../images/designer-string-concat-00.png)

Bloco combina vários valores de entrada em uma única string de texto de acordo com um modelo com marcadores de posição entre chaves. Cria-se um conector de entrada para cada nome único até o primeiro ponto. Propriedades aninhadas podem ser acessadas por meio de um ponto, e pode ser especificado um formato após uma colônia.

### Conectores de entrada

- Criados dinamicamente a partir dos nomes dos marcadores de posição. Cada conector aceita dados de qualquer tipo.

### Conectores de saída

- **Texto** - a string concatenada e formatada.

### Parâmetros

- **Modelo** - modelo de concatenação e formatação de strings. A edição do modelo
  atualiza a lista de conectores de entrada.

### Exemplos

- O modelo `Price: {price:0.00}, Qty: {qty}` com `price = 10.5` e `qty = 2`
  produz `Price: 10.50, Qty: 2`.
- O modelo `{time:HH:mm:ss} - {trade.Price}` com os conectores `time` e `trade`
  (`trade.Price = 100`) produz `09:15:00 - 100`.
- O modelo `{side} {volume} @ {trade.Price}` com os conectores `side = Buy`,
  `volume = 1`, `trade.Price = 100` produz `Buy 1 @ 100`.

## Duas propriedades de uma entrada

Comece com `{t.Price} × {t.Volume}`. As duas referências começam com `t`, portanto o bloco tem uma única entrada. Conecte o tick a ela. Adicione `{s}` ao modelo para criar uma segunda entrada para um texto já preparado. Use nomes curtos com letras latinas.

Se todos os campos forem extraídos de um objeto, um [formatador de string](string_format.md) será suficiente. Na saída, compare o número com o tick original, especialmente se o volume for fracionário.

![Parâmetros de concatenação e modelo de mensagem](../../../../../../images/designer-message-template.png)

## Conteúdo recomendado

[Formatação de strings](string_format.md)
[Notificação](notification.md)
