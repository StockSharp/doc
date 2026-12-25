# Instalación de Shell

[Instalar y eliminar aplicaciones](../installer/install_and_remove_apps.md).

## Cómo verificar la compilación

Inicie Shell desde el directorio donde instaló la aplicación. Abra **Emulación** y haga clic en el verde **+** en el panel superior. En la ventana **Plantillas**, verifique las últimas filas. En el paquete con el editor integrado, después de cuatro estrategias predefinidas, se muestran C#, F# y Python.

![Plantillas de Shell con C# y Strategy.cs seleccionados](../../images/shell-code-templates.png)

Si solo ve cuatro estrategias preconstruidas, verifique cuál archivo ejecutable activa el acceso rápido. En versiones anteriores de estas plantillas, dichas estrategias no estaban disponibles. Para ejecutar la estrategia SMA preconstruida, basta con una versión sin editor. Para trabajar con depuración, se requiere una compilación con editor.

## Ejecutar desde código fuente

Abra la carpeta raíz del proyecto en Visual Studio Code. En el terminal desde esta carpeta, ejecute los comandos para el proyecto Avalonia. Para la compilación, es necesario el SDK de .NET 10.

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

Revise los diagramas en la copia en ejecución. Dos copias de Shell pueden diferir en conexiones guardadas, estrategias y rutas de cotizaciones. Para [la primera prueba en historial](quick_start.md), no es necesario un conexión de broker.
