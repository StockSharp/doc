# Executar estratégias fora do Designer

Primeiro, salve o [diagrama](../export_import/export.md) e registre separadamente as configurações do emulador. O arquivo descreve a estratégia, mas a aplicação recebedora ainda precisa do instrumento, do histórico e das configurações de cálculo.

## Verificando no Shell

1. Em [Shell](../../shell.md) abra **Emulação**, clique em **+** e acesse a aba **Modelos**.
2. Selecione **Importar**, especifique `Sma.json`, depois adicione uma instância da lista. Se o modelo já estiver registrado, utilize a entrada existente.
3. Confira os períodos 10 e 80, o volume 1 e as velas m5. Selecione `BTCUSDT@BNBFT` e o histórico de 1 de março até o início de 4 de março de 2024 em UTC.
4. Inicie a simulação. No teste de referência, o tamanho do tick foi 0,01 e cada execução teve custo de 0,01 em comissão. Para 19 execuções, a comissão totalizou 0,19. O resultado caiu de 377,32 antes da comissão para 377,13 após a comissão, com uma posição de +1. Utilize as mesmas configurações no Designer para comparar os resultados.

![Modelos de estratégia do Shell antes da importação](../../../images/designer-shell-import.png)

## Outras opções

O comando de execução através do [Runner](../../runner.md) exige sua instalação. Para mais detalhes, veja [Exportar do Designer](../../runner/export_from_designer.md). Para uma aplicação personalizada usando a [API](../../api.md), configure a carga da estratégia, a recuperação de dados e a gestão da execução diretamente dentro da sua aplicação.
