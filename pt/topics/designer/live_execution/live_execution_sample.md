# Executar uma estratégia no Binance Futures Demo

O esquema `Sample candles` apresenta velas de cinco minutos de BTCUSDT do Binance Futures Demo. Use este exemplo para testar a ligação, iniciar a estratégia, explorar o gráfico e parar a execução.

1. Nas [definições da ligação](../connections_settings.md), adicione [Binance](../../api/connectors/crypto_exchanges/binance.md). Ative o modo de demonstração, selecione a secção Futures, introduza a chave API e o segredo da conta de demonstração e estabeleça a ligação.
2. Na pasta **Backtest**, clique com o botão direito em `Sample candles` e escolha **Em tempo real**. O Designer abre a cópia de negociação num novo separador.

   ![Comando Em tempo real no menu de contexto da estratégia de exemplo](../../../images/designer_example_of_live_trading_00.png)

3. No separador **Em tempo real** do friso, selecione a conta de demonstração em **Portfólio** e BTCUSDT em **Instrumento**.

   ![Separador Em tempo real com BTCUSDT e o botão Iniciar](../../../images/designer_example_of_live_trading_01.png)

4. Prima **Iniciar** e abra **Gráfico**. O Designer carrega as velas de cinco minutos de BTCUSDT da plataforma.

   ![Velas de cinco minutos de BTCUSDT no gráfico da estratégia](../../../images/designer_example_of_live_trading_02.png)

5. Rode a roda do rato sobre o gráfico para ampliar uma parte do histórico.

   ![Pormenor ampliado do gráfico da estratégia em execução](../../../images/designer_example_of_live_trading_03.png)

6. Prima **Parar**. Depois de parar a estratégia, **Iniciar** fica novamente disponível.

   ![Estratégia de exemplo depois de parar](../../../images/designer_example_of_live_trading_04.png)

## Ver também

[Interface de negociação em tempo real](user_interface.md)
