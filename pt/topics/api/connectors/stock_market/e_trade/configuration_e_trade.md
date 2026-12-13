# Configuração E\*TRADE

[Abrir uma conta](https://stocksharp.com/s/AseUBLSp/) · [Ambiente de testes da API](https://stocksharp.com/s/1cKrnmeU/)

Para trabalhar com um conector, tem de especificar o **nome de utilizador** e a **palavra-passe**. O **nome de utilizador** e a **palavra-passe** são fornecidos pela corretora. Para obter acesso à API, recomenda-se contactar a corretora.

O mecanismo de interação é apresentado nesta figura:

![Captura de tela de Configuração E\TRADE](../../../../../images/e-trade-settings.png)

O [E\*TRADE](../e_trade.md) utiliza o protocolo de autorização OAuth 1.0a, que requer nome de utilizador e palavra-passe através do navegador no site [E\*TRADE](https://etrade.com/). A sequência completa do procedimento de autorização é apresentada na figura seguinte:

![E\*TRADE autorização](../../../../../images/e-trade-authorization.png)

Um procedimento de autorização completo deve ser executado apenas uma vez por dia (o servidor [E\*TRADE](../e_trade.md) repõe os AccessTokens emitidos anteriormente à meia-noite EST). Se o procedimento de autorização completo já tiver sido realizado no dia atual em EST, o [ETradeMessageAdapter](xref:StockSharp.ETrade.ETradeMessageAdapter) descarrega automaticamente o AccessToken armazenado num subdiretório do algoritmo [E\*TRADE](../e_trade.md).
