# Black-Scholes

![Bloco do modelo de opções Black-Scholes no Designer](../../../../../../images/designer-black-scholes-00.png)

Este bloco é usado para criar um modelo de precificação de opções.

### Conectores de entrada

- **Opção** – um contrato para o qual é criado um modelo.

### Conectores de saída

- **Modelo** - o modelo de precificação (por exemplo, Black-Scholes).

### Parâmetros

- **Modelo de Black** — habilitar para modelo de Black, desabilitar para modelo Black-Scholes.

## Como selecionar um modelo e verificar o premium

Envie um contrato de opção para a entrada **Opção**. Para o modelo de Black-Scholes, desative a caixa de seleção **Modelo de Black**. Para o modelo de Black, ative a caixa de seleção. Passe a saída **Modelo** para o bloco [Gregas](greeks.md).

Neste exemplo, selecione uma opção de compra com strike de 110 000, escolha **Prêmio** e defina o desvio padrão para 0,28. Altere apenas o preço do ativo subjacente e compare os resultados no mesmo timestamp. Mantenha a data de avaliação e a volatilidade fixas enquanto verifica o modelo.

![Cálculo do prêmio no bloco de gregas](../../../../../../images/designer-option-premium.png)

## Ver também

[Cobertura](hedging.md)
