# Posições (opções)

**Posições (opções)** é uma apresentação gráfica da posição por opções: como o seu indicador depende do preço do ativo subjacente.

As opções escolhem-se com o mesmo filtro que no [painel de opções](option_desk.md): ativo subjacente, data de expiração, faixa de strikes e as próprias opções. O cálculo «e se» por baixo do filtro mostra a posição com outro preço do ativo subjacente e noutra data.

Na lista **Valor** escolhe-se o que representar: **Lucro/Prejuízo**, **Delta**, **Gama**, **Teta**, **Vega** ou **Rho**. Por baixo do gráfico há uma tabela de valores segundo os preços do ativo subjacente: **Preço**, Lucro/Prejuízo atual, Lucro/Prejuízo na **Expiração** e as gregas.

![Terminal opções do gráfico de posições 00](../../../../images/terminal-graph-options-positions-00.png)

## Checagem de cenário com duas opções

O exemplo modela uma compra de opção de compra e uma compra de opção de venda com a mesma data de vencimento e preço de exercício de 47 000. O gráfico mostra o valor atual e o retorno no vencimento. Alterar a cena não envia ordens.

![Valor atual e pagamento no vencimento de uma posição com duas opções](../../../../images/terminal-option-two-legs.png)

Na linha de 47 000 a remuneração no vencimento é zero, enquanto o valor antes do vencimento pode ser positivo. No preço do ativo de 47 094 a opção de compra paga 94 por unidade. No preço de 46 906 a opção de venda paga a mesma quantia. Esses valores excluem os prêmios e as comissões.

Mova a data de liquidação mantendo o prazo do contrato inalterado. Em seguida, abra a seleção de opções, remova a opção put da lista da direita e confirme a alteração. No vencimento, apenas o lado direito do gráfico de retorno permanecerá. Para retornar à situação original, adicione a opção put de volta e redefina a data.

## Conteúdo recomendado

[Painel de opções](option_desk.md)
