# Notificação

![Captura de ecrã de Notificação](../../../../../../images/designer-notice-00.png)

Bloco envia uma notificação quando os dados chegam ao seu conector de entrada. O valor é convertido para uma string via `ToString`. Você pode conectar uma [Variável](../data_sources/variable.md) para enviar um texto constante, anexar fluxos de negociação ou de velas para obter suas descrições, ou utilizar os blocos [Formatação de String](string_format.md) e [Concatenação de String](string_concat.md) para preparar uma mensagem personalizada.

### Conectores de entrada

- **Mensagem** - dados a enviar. Qualquer valor é aceite e convertido numa string.

### Parâmetros

- **Tipo** - como enviar a mensagem: com um som, numa janela pop-up, num ficheiro de registo ou para o Telegram. Os métodos são descritos na secção [Notificações](../../../../../terminal/notifications.md).
- **Telegram** - canal usado para notificações do Telegram.
- **Cabeçalho** - o cabeçalho da mensagem.

## Testar notificações com dados históricos

Para testes locais, selecione uma entrada de registro e defina um cabeçalho reconhecível, por exemplo **Verificação de ticks**. Abra **Registros** e ative as warnings. Compare o timestamp da linha de registro com o timestamp do evento de mercado dentro da mensagem. As entradas anteriores são mantidas em reinícios subsequentes.

Para receber uma única mensagem em vez de uma notificação a cada negócio, passe o sinal pelo [sinalizador](../common/flag.md). Confira no registro se a condição foi ativada. Este teste não verifica a entrega externa.

![Envio de uma notificação pelo diagrama](../../../../../../images/designer-alert-log.png)

## Conteúdo recomendado

[Formatação de strings](string_format.md)
[Concatenação de strings](string_concat.md)
[Notificações](../../../../../terminal/notifications.md)
