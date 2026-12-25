# Configuración de conexiones

La configuración de conexiones en S# Shell incluye elegir conectores y sus parámetros de conexión. La guía compartida de Designer explica cómo usar la ventana de configuración.

Consulte [Configuración de conexiones](../designer/connections_settings.md).

## Conexión a Binance Futures Demo

Para [emulación histórica](user_interface/emulation.md), los archivos de datos locales son suficientes. En este ejemplo Shell se conecta al servidor de demostración de Binance para descargar el catálogo de instrumentos y la información del cuenta de demostración.

1. En la ventana principal, haga clic en **Configuraciones → +**. Busque **Binance** en la sección **Criptomoneda** y haga clic en **Añadir**.
2. Deje solo la fila requerida habilitada. En el panel derecho, marque la casilla **Demostración**. El enlace idéntico en la parte inferior de la ventana abre el sitio web. Cambiar el modo activa o desactiva la casilla.
3. En la lista de **Secciones**, mantenga **Futuros**. Elimine Spot, Margin y Inverse Futures si estaban seleccionados. Durante la comprobación, desactive la conexión automática.

![Modo de demostración y mercado de futuros antes de introducir las claves](../../images/shell-binance-demo-00.png)

En el paquete de video, abra **Configuraciones avanzadas**. Compare las líneas **Futuros demo** con [direcciones de la red de prueba de Binance](https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info). En estos campos, el conector acepta solo el nombre del servidor.

| Grupo de configuración | Ejemplo de servidor |
|---|---|
| Direcciones WebSocket | `demo-fstream.binance.com` |
| Direcciones | `demo-fapi.binance.com` |

![Dos direcciones de futuros de demostración y filas para otros mercados](../../images/shell-binance-servers-00.png)

Vuelva a **Configuración básica** y complete los campos **Clave** y **Secreto** con las credenciales de una cuenta de demostración. No utilice las claves de la cuenta principal. Pulse **Verificar** y luego **OK**. En la demostración se usó un perfil de prueba para proporcionar las credenciales. En un inicio normal debe completar los campos en Shell.

### Prueba la conexión sin colocar órdenes

Haga clic en **Conectar**. Espere hasta que el botón cambie a **Desconectar**. En la sección **Común**, verifique el instrumento y los contadores del portafolio. El catálogo puede cargarse en partes. Compara el número de portafolios con el valor original, ya que podría haber existido anteriormente un portafolio local para pruebas.

Abra **Instrumentos**, haga clic en **+** y escriba `BTCUSDT` en la búsqueda de la izquierda. Entre los resultados hay contratos con una fecha en el código. Por ejemplo, seleccione el código exacto `BTCUSDT` y el mercado `BNBFT`. La tabla de la derecha muestra los instrumentos incluidos en la lista de observación.

![Búsqueda de futuros BTCUSDT y código del mercado](../../images/shell-binance-filter-00.png)

## Agregar un conector desde NuGet

Busque en [NuGet.org](https://www.nuget.org/) el paquete de su bróker o bolsa. Para los paquetes del repositorio privado de StockSharp, agregue `https://nuget.stocksharp.com/x/v3/index.json` como origen de NuGet y configure la autenticación. [Configurar NuGet](../api/setup.md)

En el administrador de paquetes NuGet de Visual Studio o Rider, seleccione el proyecto `Shell.Avalonia` y el origen del paquete, e instale el conector. Los siguientes comandos agregan el conector de Interactive Brokers e inician Shell. Ejecútelos desde la raíz del código fuente de Shell. [Paquete de Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Abra **Configuración de conexiones** en Shell, haga clic en **+** y seleccione el nuevo conector. Introduzca sus parámetros de conexión. [Configuración de conectores](connections_settings/connector_settings.md)

### Verifique la instalación con Kraken

En **Configuración de conexión**, haga clic en **+** y escriba `Kraken`. Si el mercado ya está en la lista, no es necesario agregar el paquete al proyecto nuevamente.

Si la búsqueda no devuelve resultados, verifique la lista general `Shell/common_connectors.props` y las referencias a paquetes en el proyecto de la aplicación. En nuestro ejemplo, en `Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj`, se ha agregado una línea al grupo `ItemGroup` con dependencias.

```xml
<PackageReference Include="StockSharp.Kraken" Version="$(StockSharpVer)" />
```

Construya el proyecto y arranque la aplicación actualizada. En la compilación verificada, [StockSharp.Kraken 5.0.199](https://www.nuget.org/packages/StockSharp.Kraken/5.0.199) ha sido restaurado. La versión específica depende de la propiedad `StockSharpVer` y de las versiones disponibles en la fuente del paquete.

![Kraken en la lista de conectores tras recompilar](../../images/shell-kraken-filter-00.png)

Destacar **Kraken** y hacer clic en **Añadir**. Los parámetros del adaptador seleccionado aparecerán. En esta etapa, es posible hacer clic en **Cancelar**. El paquete permanece en la aplicación y la cadena de conexión no se guarda. Se requieren credenciales específicas para este mercado para verificar el acceso a la cuenta.

![Configuración de Kraken sin credenciales](../../images/shell-kraken-setup-00.png)

### Compruebe qué versión está ejecutándose

En `obj/project.assets.json` busque el nombre y versión del paquete. Al lado de la aplicación en ejecución, verifique la misma dependencia en el archivo `.deps.json`. En el ejemplo para Kraken, ambas listas muestran `StockSharp.Kraken/5.0.199`. Sin embargo, las propiedades de la biblioteca indican `5.0.0`.

Si la lista de conexiones no ha cambiado, verifique la ruta de inicio, la configuración de compilación y el checksum de los DLL en el directorio del programa y del paquete para la misma plataforma. Si se detectan desacuerdos, reconstruya la aplicación en un directorio vacío. La presencia de un adaptador en la lista y el acceso a la cuenta se verifican de forma independiente.
