# Depurar una DLL en Visual Studio y Visual Studio Code

Visual Studio proporciona un mecanismo para adjuntarse a procesos en ejecución mediante el depurador de Visual Studio. El depurador de Visual Studio se describe con más detalle en la documentación [Adjuntar a procesos en ejecución](https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2022). El proceso de depuración se demostrará con el ejemplo de una estrategia añadida en la sección [Uso de DLL](../using_dll.md).

1. Para adjuntarse a un proceso e iniciar la depuración de una estrategia DLL, debe estar cargada en memoria. La DLL se carga en memoria después de [añadir la estrategia](../using_dll.md). Una vez cargada la DLL en memoria, puede adjuntarse al proceso.

![Designer creación de estrategia DLL 01](../../../../images/designer-creation-strategy-dll-01.png)

2. En Visual Studio, seleccione **Depurar -> Adjuntar al proceso**.

![Designer Depuración de un cubo DLL con Visual Studio 00](../../../../images/designer-debugging-dll-using-visual-studio-00.png)

3. En el cuadro de diálogo **Asociar al proceso**, busque el proceso **Designer.exe** en la lista **Procesos disponibles** al que desea adjuntarse.

![Designer Depuración de un cubo DLL con Visual Studio 01](../../../../images/designer-debugging-dll-using-visual-studio-01.png)

Si el proceso se ejecuta bajo otra cuenta de usuario, debe marcar la casilla **Mostrar procesos de todos los usuarios**.

4. Es importante que la ventana **Asociar a** especifique el tipo de código que debe depurarse. El parámetro predeterminado **Automático** intenta determinar el tipo de código que se debe depurar, pero no siempre identifica correctamente el tipo de código. Para establecer manualmente el tipo de código, debe realizar los siguientes pasos.

- En el campo **Adjuntar a**, haga clic en **Seleccionar**.
- En el cuadro de diálogo **Seleccionar tipo de código**, haga clic en el botón **Depurar estos tipos de código** y seleccione los tipos para depuración.
- Haga clic en OK.

![Designer Depuración de un cubo DLL con Visual Studio 02](../../../../images/designer-debugging-dll-using-visual-studio-02.png)

5. Haga clic en el botón **Adjuntar**.

6. En Visual Studio, establezca puntos de interrupción en el código. Si los puntos de interrupción son rojos y están rellenos de rojo ![Designer Depuración de un cubo DLL con Visual Studio 03](../../../../images/designer-debugging-dll-using-visual-studio-03.png) (y Studio está en modo de depuración), significa que se cargó la versión exacta de la DLL. Si los puntos de interrupción son rojos y están rellenos de blanco ![Designer Depuración de un cubo DLL con Visual Studio 04](../../../../images/designer-debugging-dll-using-visual-studio-04.png) (y Studio está en modo de depuración), significa que se cargó una versión incorrecta de la DLL.

7. En el ejemplo, el punto de interrupción se establece en la primera línea del método **public void ProcessCandle(Candle candle)**. Cuando la estrategia se ejecuta en [Designer](../../../designer.md), en cuanto los valores de velas comiencen a pasarse a la DLL, Visual Studio se detendrá en el punto de interrupción. Desde allí, puede seguir la ejecución del código:

![Designer Depuración de un cubo DLL con Visual Studio 05](../../../../images/designer-debugging-dll-using-visual-studio-05.png)

> [!WARNING]
> Cuando el código se detiene bajo el depurador, todos los procesos dentro del programa **Designer** se suspenden. Si el programa está conectado a negociación real, en caso de una detención prolongada bajo el depurador se producirán desconexiones.

## Adjuntar desde Visual Studio Code

Compile la biblioteca con símbolos de depuración. Abra el código fuente de la misma compilación y coloque el archivo `.pdb` correspondiente junto a la DLL. En Designer, cargue [la estrategia desde la biblioteca](../using_dll.md). En el editor, elija la configuración para adjuntar el depurador de código administrado y especifique el identificador de proceso de Designer en ejecución.

1. Establezca un punto de interrupción en la línea ejecutable dentro del manejador del libro de órdenes y conecte al proceso. Verifique que el depurador haya cargado los símbolos.
2. Ejecute un ensayo histórico local. Al pausar, verifique `book.Bids[0]` y `book.Asks[0]`. En el ejemplo del primer screenshot, los precios son 305,23 y 305,25.
3. Pase la línea con **F10**, presione **F5** y compara la siguiente captura. Elimine el punto de interrupción y continúe con la ejecución antes de desconectar.

Para esta configuración de `netcoredbg` en Windows, use solo letras latinas y dígitos en los nombres de los paths que llevan al ejecutable del depurador. Si un punto de interrupción permanece inactivo, revise primero el proceso, la ruta del DLL y el archivo de símbolos correspondiente.

![Mejores precios de compra y venta en el punto de interrupción](../../../../images/designer-debugger-depth.png)

## Véase también

[Exportación de estrategias](../../export_import/export.md)
