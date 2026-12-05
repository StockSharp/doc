# Configuración de conexiones

La configuración de conexiones en S# Shell incluye elegir conectores y sus parámetros de conexión. La guía compartida de Designer explica cómo usar la ventana de configuración.

Consulte [Configuración de conexiones](../designer/connections_settings.md).

## Agregar un conector desde NuGet

Busque en [NuGet.org](https://www.nuget.org/) el paquete de su bróker o bolsa. Para los paquetes del repositorio privado de StockSharp, agregue `https://nuget.stocksharp.com/x/v3/index.json` como origen de NuGet y configure la autenticación. [Configurar NuGet](../api/setup.md)

En el administrador de paquetes NuGet de Visual Studio o Rider, seleccione el proyecto `Shell.Avalonia` y el origen del paquete, e instale el conector. Los siguientes comandos agregan el conector de Interactive Brokers e inician Shell. Ejecútelos desde la raíz del código fuente de Shell. [Paquete de Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Abra **Configuración de conexiones** en Shell, haga clic en **+** y seleccione el nuevo conector. Introduzca sus parámetros de conexión. [Configuración de conectores](connections_settings/connector_settings.md)
