# Configuração gráfica do OSL

Para todos os produtos [S#](../../../../api.md), a configuração gráfica da conexão é realizada na [janela de configurações de conexão](../../../graphical_user_interface/connection_settings_window.md).

Selecione **OSL** nas configurações de conexão e conecte-se. Procure `BTCUSD@OSL` e abra o livro de ofertas.

Para acessar dados públicos, deixe os dois campos de credenciais em branco. Ao carregar um perfil da OSL Global, o conector preserva o identificador do perfil e deixa as chaves em branco.

- `Key` - chave da API.
- `Secret` - segredo da API.
- `IsProfessional` (PI) - Por padrão, o conector mostra os pares ativos com a marca `retailAvailable`. Para uma conta de investidor profissional, ative `PI` para listar os pares com a marca `piAvailable`. Essa opção não concede permissão para negociar.

## Veja também

[Conectores](../../../connectors.md)

[Configuração gráfica](../../graphical_configuration.md)

[Criando Seu Próprio Conector](../../creating_own_connector.md)

[Salvar e carregar configurações](../../save_and_load_settings.md)
