# Sinalizador

![Designer sinalizador](../../../../../../images/designer-flag-00.png)

O componente "Flag" é usado para gerir um sinalizador binário, que pode ser definido ou reposto com base nos sinais recebidos.

## Conectores de entrada

- **Acionador**: Aceita qualquer valor exceto `False`. Define o sinalizador ao receber o primeiro valor adequado. Se o sinalizador já estiver definido, os sinais seguintes são ignorados até que seja reposto.
- **Repor**: Aceita qualquer valor exceto `False`. Repõe o sinalizador, permitindo-lhe responder a disparadores posteriores.

## Conectores de saída

- **Sinal**: Emite um sinal quando o sinalizador é definido.

## Como permitir uma entrada por sessão

Após o primeiro impulso, a bandeira mantém seu estado. Para a próxima sessão, conecte uma ramificação separada de reset. Defina o intervalo de reset em [Horário de negociação](../time/working_time.md). Foque o resultado diretamente em **Redefinir**, e através da negação lógica em **Gatilho**. Durante o intervalo de reset, o reset é permitido e a iniciativa é bloqueada.

Verifique o bloco sem velas. Se a fonte não fornecer um evento durante a reinicialização, o início de um novo dia não alterará o estado. Escolha o intervalo contendo eventos de entrada e compare o número de disparos.

![Ramo do horário da sessão para redefinir o sinalizador](../../../../../../images/designer-session-flag.png)
