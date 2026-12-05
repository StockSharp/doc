# Definições de ligações

A configuração de conexões no S# Shell inclui a escolha dos conectores e de seus parâmetros de conexão. O guia compartilhado do Designer explica como usar a janela de configurações.

Consulte [Definições de ligações](../designer/connections_settings.md).

## Adicionar um conector do NuGet

No [NuGet.org](https://www.nuget.org/), procure o pacote do conector para a sua corretora ou bolsa. Para pacotes da fonte privada da StockSharp, adicione `https://nuget.stocksharp.com/x/v3/index.json` como fonte do NuGet e configure a autenticação. [Configurar o NuGet](../api/setup.md)

No gerenciador de pacotes NuGet do Visual Studio ou do Rider, selecione o projeto `Shell.Avalonia` e a fonte do pacote, e instale o conector. Os comandos abaixo adicionam o conector da Interactive Brokers e iniciam o Shell. Execute-os na raiz do código-fonte do Shell. [Pacote da Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

No Shell, abra **Definições de ligações**, clique em **+** e selecione o novo conector. Preencha os parâmetros de ligação. [Definições dos conectores](connections_settings/connector_settings.md)
