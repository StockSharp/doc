# Instalar o Shell

[Instalar e remover aplicações](../installer/install_and_remove_apps.md).

## Como verificar a build

Inicie o Shell a partir do diretório onde instalou o aplicativo. Abra **Emulação** e clique no verde **+** no painel superior. Na janela **Modelos**, verifique as últimas linhas. No pacote com o editor integrado, após as quatro estratégias pré-definidas, são exibidas C#, F# e Python.

![Modelos do Shell com C# e Strategy.cs selecionados](../../images/shell-code-templates.png)

Se você vê apenas quatro estratégias pré-construídas, verifique qual arquivo executável lança o atalho. Em versões anteriores desses modelos, essas estratégias não estavam disponíveis. Para executar a estratégia SMA pré-construída, basta ter uma versão sem o editor. Para trabalhar com depuração, é necessário um build com o editor.

## Executando a partir do código-fonte

Abra a pasta raiz do projeto no Visual Studio Code. No terminal dessa pasta, execute os comandos do projeto Avalonia. Para a compilação, é necessário o SDK .NET 10.

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Verifique os diagramas na cópia em execução. Duas cópias do Shell podem diferir nos conectores salvos, estratégias e caminhos de cotação. Para [o primeiro teste com histórico](quick_start.md), não é necessário uma conexão com o corretor.
