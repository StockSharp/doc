# OSL

O conector **OSL** dá acesso ao mercado à vista da OSL Hong Kong ProTrade. Selecione `BTCUSD@OSL` ou `BTCHKD@OSL` para consultar dados públicos sem chaves de API.

As cotações, os negócios e os instantâneos do livro de ofertas com até 15 níveis de cada lado chegam por WebSocket. O conector usa REST para consultar instrumentos e velas, enviar ordens e cancelá-las. As alterações de saldo, as atualizações de ordens e as execuções da conta chegam por WebSocket.

A OSL não oferece acesso à API de negociação aos clientes de varejo comuns. As operações de conta exigem credenciais da OSL Hong Kong. Ordens limitadas e a mercado exigem a permissão `SPOT_TRADE`. Informe a quantidade em unidades do ativo base.

## Veja também

[Conectores](../../connectors.md)

[Configuração gráfica](../graphical_configuration.md)

[Salvar e carregar configurações](../save_and_load_settings.md)

[Criando Seu Próprio Conector](../creating_own_connector.md)

[Ordens](../../orders_management.md)

[Criar nova ordem](../../orders_management/create_new_order.md)
