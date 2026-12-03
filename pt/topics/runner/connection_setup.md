# Configuração da Ligação

O **Runner**, além de [exportar definições através do Designer](export_from_designer.md), permite configurar o programa através da sua interface de consola. Para isso, é necessário executar o programa com o comando **setup**:

```cmd
stocksharp.studio.runner setup
```

Será apresentado um menu:

![Configuração da Ligação 1 (1)](../../images/runner-setup-1.png)

Ao selecionar o item Ligações, o programa entrará no modo de configuração do conector:

![Configuração da Ligação 2 (1)](../../images/runner-setup-2.png)

Aqui pode editar uma ligação guardada anteriormente ou criar uma nova:

![Configuração da Ligação 3 (1)](../../images/runner-setup-3.png)

Depois de selecionar o tipo pretendido da nova ligação, o programa passará para o menu de edição das respetivas definições:

![Configuração da Ligação 4](../../images/runner-setup-4.png)

Para a [Binance](../api/connectors/crypto_exchanges/binance.md), é necessário introduzir as suas definições principais:

![Configuração da Ligação 5](../../images/runner-setup-5.png)

![Configuração da Ligação 6](../../images/runner-setup-6.png)

![Configuração da Ligação 7](../../images/runner-setup-7.png)

Para verificar a correção dos dados introduzidos, selecione **Verificar**:

![Configuração da Ligação 8](../../images/runner-setup-8.png)

A verificação da ligação será iniciada:

![Configuração da Ligação 9](../../images/runner-setup-9.png)

Em caso de sucesso, será apresentada uma mensagem:

![Configuração da Ligação 10](../../images/runner-setup-10.png)

Depois de introduzir todas as definições e as verificar, deve premir **Guardar**:

![Configuração da Ligação 11](../../images/runner-setup-11.png)

Na pasta Data, será criado um ficheiro **connector.json** (se ainda não tiver sido criado), que conterá as definições guardadas.

Para configurar a integração com o [Telegram](../telegram_services.md), selecione o item de menu:

![Configuração da Ligação 1 (2)](../../images/runner-telegram-1.png)

E autentique-se por um método conveniente:

![Configuração da Ligação 2 (2)](../../images/runner-telegram-2.png)

Para autenticação por token, introduza o token de [https://stocksharp.com/pt/profile/](https://stocksharp.com/pt/profile/):

![Perfil](../../images/stocksharp-account-profile.png)

Em caso de sucesso, o programa apresentará as opções de operação do Telegram disponíveis:

![Configuração da Ligação 3 (2)](../../images/runner-telegram-3.png)
