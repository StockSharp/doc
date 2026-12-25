# Gregas

![Captura de ecrã de Gregas](../../../../../../images/designer-greek-00.png)

Este bloco é usado para calcular os principais "Gregos": Delta, Gamma, Vega, Theta, Rho no momento atual.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).
- **Preço do ativo subjacente** - o preço do ativo subjacente.
- **Desvio máximo** indica a volatilidade em formato decimal para calcular o prêmio e as gregas.
- **Prêmio** - o preço da opção. Com ele, o bloco encontra a volatilidade implícita quando **Valor** é IV; para os restantes valores não é necessário.

### Conectores de saída

- **Resultado** — o indicador selecionado, premium ou volatilidade implícita.

### Parâmetros

- **Valor** - pode assumir o tipo de "Grego" Delta, Gamma, Vega, Theta, Rho, bem como Prêmio (preço da opção segundo o modelo) e IV (volatilidade implícita em percentagem segundo a entrada **Prêmio**), e determina que valor será emitido pelo bloco.

## Como verificar o delta

Para calcular o prêmio e as gregas, informe a volatilidade em formato decimal. Por exemplo, para 28%, use 0,28. Para o cálculo inverso, escolha a volatilidade implícita e passe o preço da opção para a entrada **Prêmio**. A saída indica a volatilidade em porcentagem.

Mantenha fixos o horário e os demais parâmetros do modelo. Parta do preço de 109 960 do ativo subjacente e calcule os prêmios a 109 970 e 109 950. Divida a diferença entre os prêmios por 20 e compare a aproximação com o delta no preço inicial. Neste exemplo, a variação usada é de um ponto percentual para vega e rho e de um dia para theta.

![Seleção de uma grega para uma opção](../../../../../../images/designer-option-greeks.png)

## Ver também

[Black-Scholes](black_scholes.md)
