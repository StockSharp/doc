# Posição

![Designer posição 00](../../../../../../images/designer-position-00.png)

O elemento é utilizado para obter informação sobre a alteração da posição para o instrumento e a carteira especificados.

### Conectores de entrada

- **Instrumento** - o instrumento para o qual pretende obter uma posição.
- **Carteira** - a carteira para a qual pretende obter uma posição.

### Conectores de saída

- **Posição** - o valor numérico da posição no instrumento ou o montante atual de fundos disponíveis na conta. Este valor é gerado quando a posição ou os fundos se alteram e depois de a estratégia ser iniciada.

### Parâmetros

- **Dinheiro** - quando a marcação na entrada está definida, o elemento aceita apenas a carteira; a posição monetária da carteira selecionada é passada para a saída do elemento.

## Sinal de reentrada com posição aberta

Compare a posição atual com zero e combine o resultado com o sinal de entrada usando uma [condição lógica](../common/logical_condition.md) **E**. Uma vez executada a compra, o segundo sinal não será ativado. Até a primeira execução, a posição pode permanecer zero. Durante esse intervalo, monitore também o estado da ordem ativa.

![Condição E para exigir um sinal e uma posição zerada](../../../../../../images/designer-entry-gate.png)

## Conteúdo recomendado

[Proteger posição](protect.md)
