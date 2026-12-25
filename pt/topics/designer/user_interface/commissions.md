# Comissões

No painel [Definições de testes históricos](components/backtesting_settings.md), pode definir as definições de monitorização de comissões.

Na janela **Comissões**, deve selecionar o tipo de comissão, definir o valor da comissão e a condição sob a qual a comissão será cobrada.

![Designer Regra de comissão](../../../images/designer-commission-rule.png)

### Lista de tipos de comissão

Lista de tipos de comissão

- **Ordens (número)** - a comissão pelo número de ordens.
- **Ordem** - a comissão pela ordem.
- **Ordem (volume)** - a comissão pelo volume na ordem.
- **Negócio (número)** - a comissão pelo número de negociações.
- **Negócio (preço)** - a comissão pelo preço da negociação.
- **Negócio** - a comissão pela negociação.
- **Negócio (volume)** - a comissão pelo volume na ordem.
- **Instrumento** - a comissão do instrumento.
- **Instrumento (tipo)** - a comissão do tipo de instrumento.
- **Volume de negócios** - a comissão pelo volume de negócios.
- **Mercado** - a comissão do mercado.

## Por negociação ou por unidade de volume

Em configurações avançadas do emulador, abra **Comissão**. Realize três testes históricos com uma única ordem de compra de volume 3. Primeiro, remova as comissões, depois selecione **Negócio**, e substitua esta regra por **Negócio (volume)**. Defina ambas as regras com uma taxa absoluta de 2 e um mínimo de 0.

| Regra | Comissão | Resultado líquido no P/L de 2,94 |
|---|---:|---:|
| Número | 0 | 2,94 |
| Por negócio | 2 | 0,94 |
| Por unidade | 6 | -3,06 |

Neste exemplo, a posição permanece aberta. Se o resultado for diferente, verifique se ambas as regras estão ativas simultaneamente e compare o número de execuções.

![Seleção da regra de comissão do simulador](../../../images/designer-trade-fee.png)
