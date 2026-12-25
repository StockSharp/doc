# Definições de ligações

A configuração de conexões no S# Shell inclui a escolha dos conectores e de seus parâmetros de conexão. O guia compartilhado do Designer explica como usar a janela de configurações.

Consulte [Definições de ligações](../designer/connections_settings.md).

## Conexão com a Binance Futures Demo

Para [emulação histórica](user_interface/emulation.md), arquivos de dados locais são suficientes. Neste exemplo, o Shell conecta-se ao servidor de demonstração da Binance para baixar o catálogo de instrumentos e as informações do conta de demonstração.

1. Na janela principal, clique em **Configurações → +**. Encontre **Binance** na seção **Criptomoeda** e clique em **Adicionar**.
2. Deixe apenas a linha exigida habilitada. No painel direito, marque a caixa de seleção **Demonstração**. O link idêntico no fundo da janela abre o site. Alternar o modo alterna a marcação da caixa.
3. Na lista **Seções**, mantenha **Futuros**. Remova Spot, Margin e Inverse Futures se estes estiverem selecionados. Durante a verificação, desative a conexão automática.

![Modo de demonstração e mercado futuro antes de inserir as chaves](../../images/shell-binance-demo-00.png)

No pacote do vídeo, abra **Configurações avançadas**. Compare as linhas **Futuros de demonstração** com [endereços da rede de teste da Binance](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info). Nos campos do conector, aceita apenas o nome do servidor.

| Grupo de configurações | Servidor de exemplo |
|---|---|
| Endereços WebSocket | `demo-fstream.binance.com` |
| Endereços | `demo-fapi.binance.com` |

![Dois endereços de futuros de demonstração e linhas dos demais mercados](../../images/shell-binance-servers-00.png)

Volte ao **Configurações Básicas** e preencha os campos **Chave** e **Segredo** com um par de uma conta de demonstração. Não use chaves da conta principal. Clique em **Verificar**, em seguida em **OK**. No demonstração, os dados para gravação foram transmitidos por meio de um perfil de teste. Quando executado normalmente, esses campos precisam ser preenchidos no Shell.

### Testar a conexão sem colocar ordens

Clique em **Conectar**. Aguarde até que o botão mude para **Desconectar**. Na seção **Comum**, verifique os contadores de instrumento e de portfólio. O catálogo pode carregar em partes. Compare o número de portfólios com o valor original, pois pode ter existido anteriormente um portfólio local para testes.

Abra **Instrumentos**, clique em **+** e digite `BTCUSDT` na busca da esquerda. Entre os resultados há contratos com uma data no código. Por exemplo, selecione o código exato `BTCUSDT` e a bolsa `BNBFT`. A tabela da direita mostra os instrumentos incluídos na lista de observação.

![Busca de futuros BTCUSDT e código do mercado](../../images/shell-binance-filter-00.png)

## Adicionar um conector do NuGet

No [NuGet.org](https://www.nuget.org/), procure o pacote do conector para a sua corretora ou bolsa. Para pacotes da fonte privada da StockSharp, adicione `https://nuget.stocksharp.com/x/v3/index.json` como fonte do NuGet e configure a autenticação. [Configurar o NuGet](../api/setup.md)

No gerenciador de pacotes NuGet do Visual Studio ou do Rider, selecione o projeto `Shell.Avalonia` e a fonte do pacote, e instale o conector. Os comandos abaixo adicionam o conector da Interactive Brokers e iniciam o Shell. Execute-os na raiz do código-fonte do Shell. [Pacote da Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

No Shell, abra **Definições de ligações**, clique em **+** e selecione o novo conector. Preencha os parâmetros de ligação. [Definições dos conectores](connections_settings/connector_settings.md)

### Verifique a instalação com Kraken

Em **Configurações de conexão**, clique em **+** e digite `Kraken`. Se a bolsa já está na lista, não é necessário adicionar o pacote ao projeto novamente.

Se a pesquisa não retornar nada, verifique a lista geral `Shell/common_connectors.props` e as referências aos pacotes no projeto da aplicação. No nosso exemplo, em `Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj`, foi adicionada uma linha ao grupo `ItemGroup` com dependências.

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

Construa o projeto e inicie a aplicação atualizada. No build verificado, [StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) foi restaurado. A versão específica depende da propriedade `StockSharpVer` e das versões disponíveis na fonte do pacote.

![Kraken na lista de conectores após a recompilação](../../images/shell-kraken-filter-00.png)

Destaque **Kraken** e clique em **Adicionar**. Os parâmetros do adaptador selecionado serão exibidos. Nesta etapa, é possível clicar em **Cancelar**. O pacote permanece no aplicativo e a cadeia de conexão não será salva. São necessárias credenciais específicas para esta bolsa para verificar o acesso à conta.

![Configuração da Kraken sem credenciais](../../images/shell-kraken-setup-00.png)

### Verifique qual build está em execução

No `obj/project.assets.json` encontre o nome e a versão do pacote. Ao lado da aplicação em execução, verifique a mesma dependência no arquivo `.deps.json`. No exemplo para Kraken, ambas as listas mostram `StockSharp.Kraken/5.0.199`. No entanto, as propriedades da biblioteca indicam `5.0.0`.

Se a lista de conexões não mudou, verifique o caminho de inicialização, a configuração de compilação e o checksum do DLL no diretório do programa e do pacote para a mesma plataforma. Caso haja discrepâncias, rec compile o aplicativo em um diretório vazio. A presença de um adaptador na lista e o acesso à conta são verificados separadamente.
