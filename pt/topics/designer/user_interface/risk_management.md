# Gestão de risco

Abra uma estratégia e selecione **Riscos** no separador [**Backtest**](components/backtesting_settings.md) ou [**Em tempo real**](components/live_settings.md). Pare a estratégia antes de editar as regras. **OK** guarda as regras com a configuração. **Cancelar** descarta as alterações.

Na janela Riscos, é necessário selecionar uma **Regra de risco**, configurar a condição de acionamento da **Regra de risco** e a ação (Fechar posições, Parar negociação, Cancelar ordens) que será executada quando ocorrer a condição da **Regra de risco**.

Pode configurar várias regras do mesmo tipo com ações diferentes. Para cada mensagem verificada, a estratégia executa a ação da primeira regra aplicável na lista guardada. No exemplo abaixo, um volume da ordem de pelo menos 20 aciona a primeira regra, que cancela ordens.

![Designer Regra de risco](../../../images/designer-risk-rule.png)

### Lista de regras de risco

Lista de regras de risco

- **P/L** - uma regra de risco que monitoriza o tamanho do lucro/prejuízo.
- **Posição** - uma regra de risco que monitoriza o tamanho da posição.
- **Posição (tempo)** - uma regra de risco que monitoriza o tempo de vida de uma posição.
- **Comissão** - uma regra de risco que monitoriza o tamanho da comissão.
- **Deslizamento** - uma regra de risco que monitoriza o valor do slippage.
- **Preço da ordem** - uma regra de risco que monitoriza o preço de uma ordem.
- **Volume da ordem** - uma regra de risco que monitoriza o volume de uma ordem.
- **Ordem (frequência)** - uma regra de risco que monitoriza a frequência de colocação de ordens.
- **Erro no registo/cancelamento da ordem** - uma regra de risco que monitoriza o número de erros durante o registo/cancelamento de ordens.
- **Preço do negócio** - uma regra de risco que monitoriza o preço de um negócio.
- **Negócio (volume)** - uma regra de risco que monitoriza o volume de um negócio.
- **Negócio (frequência)** - uma regra de risco que monitoriza a frequência de realização de negócios.
- **Erro** - uma regra de risco que monitoriza o número de quaisquer erros.

## Testar a fronteira de um limite de risco

Em **Teste histórico → Riscos**, adicione uma regra **Volume da ordem** com ação **Parar de negociar**. Para uma ordem de 3 unidades, realize três testes independentes com limiares de 4, 3 e 2. Substitua a mesma regra.

No primeiro caso, a ordem é executada. Nos outros dois casos, o mecanismo de proteção é ativado. A igualdade ao limite já é suficiente. Verifique o valor na advertência em relação ao volume da ordem, depois abra **Negócios** e confira se a execução real ocorreu.

![Regra de risco por volume da ordem](../../../images/designer-volume-risk.png)
