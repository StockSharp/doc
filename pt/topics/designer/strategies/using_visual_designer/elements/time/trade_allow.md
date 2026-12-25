# A negociação é permitida

![Captura de ecrã de A negociação é permitida](../../../../../../images/designer-tradealloweddiagramelement-00.png)

Este bloco é utilizado para verificar se a negociação é atualmente permitida. São verificadas as seguintes condições:

- Todas as subscrições da estratégia a dados de mercado devem estar no estado [Online](../../../../../api/market_data/subscriptions.md) (a receber dados em tempo real).
- Todos os indicadores devem estar [formados](../../../../../api/indicators.md).
- A estratégia deve funcionar no modo completo de negociação.
- Em [modo de negociação](../../../../live_execution/user_interface.md), o momento do evento de entrada não deve ser anterior ao horário de início da estratégia. Permite-se um evento com o mesmo timestamp.

### Conectores de entrada


- **Acionador** - o sinal que determina o momento em que a verificação deve ser efectuada.

### Conectores de saída


- **Sinalizador** - um sinalizador que determina se a sessão de negociação está ativa.

## Prontidão e cronograma

Conecte **Horário de trabalho** e **A negociação é permitida?** a diferentes entradas do **E**. Compare o resultado nas primeiras velas enquanto a SMA é calculada. Se a verificação for acionada pela vela em si, pode passar antes que a média móvel seja atualizada. Acione um sinal a partir da saída da média móvel e repita o teste. Uma resposta positiva indica a prontidão da estratégia no momento da verificação e, por si só, não confirma a submissão da ordem.

![Verificações separadas do horário e da prontidão da estratégia](../../../../../../images/designer-trading-readiness.png)

## Ver também

[Hora atual](current_time.md)
