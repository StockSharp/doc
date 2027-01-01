# Configurações do conector OSL

Para acessar dados públicos, deixe os dois campos de credenciais em branco. Ao carregar um perfil da OSL Global, o conector preserva o identificador do perfil e deixa as chaves em branco.

## Parâmetros de conexão

- `Key` - chave da API.
- `Secret` - segredo da API.
- `IsProfessional` (PI) - Por padrão, o conector mostra os pares ativos com a marca `retailAvailable`. Para uma conta de investidor profissional, ative `PI` para listar os pares com a marca `piAvailable`. Essa opção não concede permissão para negociar.

A OSL não oferece acesso à API de negociação aos clientes de varejo comuns. As operações de conta exigem credenciais da OSL Hong Kong. Ordens limitadas e a mercado exigem a permissão `SPOT_TRADE`. Informe a quantidade em unidades do ativo base.

## Documentação oficial da API

- [Acesso à API](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [Dados em tempo real (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
