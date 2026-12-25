# Interface

Abra a cópia de negociação da estratégia na pasta **Em tempo real**. No separador **Em tempo real** do friso, selecione o **Portfólio** e o **Instrumento**. Prima **Iniciar** para executar a estratégia e **Parar** para terminar a execução.

![Cópia de negociação no Designer](../../../images/designer-interface-live-trade-00.png)

O separador da estratégia mostra o gráfico, as ordens, as transações, as posições e as estatísticas. Abra outros painéis a partir do grupo de componentes. Consulte as [definições de negociação em tempo real](../user_interface/components/live_settings.md).

Ao adicionar uma estratégia a **Em tempo real**, o Designer copia o [esquema](../strategies/using_visual_designer.md) ou o [código](../strategies/using_code.md) original. Edite o original na pasta **Backtest**. Ao iniciar a cópia de negociação depois de alterar o original, o Designer pergunta se a pretende atualizar.

![Confirmação para atualizar a cópia de negociação](../../../images/designer-interface-live-trade-01.png)

- **Sim** aplica as alterações do original e inicia a cópia atualizada.
- **Não** inicia a cópia de negociação guardada.
- **Cancelar** mantém a estratégia parada.

## Conecte-se e inicie uma instância de estratégia

Verifique o estado da conexão separadamente do estado da estratégia no [Panorama de Estratégias](strategies_dashboard.md). Após selecionar o portfólio e o instrumento, execute apenas a linha necessária. Certifique-se de que o gráfico para este documento específico seja atualizado. Para parar, selecione a mesma linha e aguarde a conclusão. O programa pode permanecer conectado após parar a instância da estratégia.

## Ver também

[Definições da ligação](../connections_settings.md)
