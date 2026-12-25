# Cobertura

> [!NOTE]
> Esta página descreve um bloco de versões anteriores do Designer, omitido da paleta atual.

O cubo é usado para cobrir posições sobre opções.

### Conectores de entrada

- **Modelo** - o modelo de cálculo (por exemplo, Black-Scholes).
- **Instrumento** - o instrumento, o ativo subjacente.
- **Volume** - o valor numérico do volume.
- **Posição por ativo subjacente** - a posição pelo ativo subjacente.
- **Sinalizador** - o sinal que inicia o processo de cobertura.

### Conectores de saída

- **Ordem** - a ordem registada que pode ser usada para obter negócios sobre ela usando o elemento **Negócios por ordem** e apresentá-los no gráfico usando o cubo **Painel de gráfico**

### Parâmetros

- **Tipo de cobertura** - o tipo de cobertura, que pode assumir os valores Delta, Gamma, Vega, Theta ou Rho.

## Como verificar um diagrama antigo

Comece com o [cesta](basket.md) e o cálculo do delta na paleta atual. Utilize um único retrato para comparar os valores após cada execução e após a segunda transação. Calcular o risco sozinho não envia uma ordem de hedge de futuros. Ao migrar o diagrama, teste a lógica de decisão, o limite de volume e a confirmação de execução separadamente no simulador local.

## Conteúdo recomendado

[Cotação de opções](options_quoting.md)
