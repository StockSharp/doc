# Editor de código y depurador

¿Por qué la estrategia no abrió una posición en una vela concreta? En Designer para escritorio (Avalonia) puede pausar una prueba histórica local e inspeccionar los indicadores en el momento de la decisión. El depurador admite estrategias en C#, F# y Python.

## Comprobar una señal de medias móviles

1. Abra el ejemplo de C# `SmaStrategy` en **Pruebas históricas**. Por defecto, la media corta utiliza 30 velas y la larga, 80.

2. En los ajustes de la prueba, seleccione el almacenamiento local, el formato de datos, un instrumento y un periodo con historial. Compruebe el intervalo de `CandleType`. Por defecto se usan velas de un minuto.

3. Busque el método `OnProcess` en el código fuente. Coloque el cursor en la siguiente línea y pulse **F9** o haga clic a la izquierda del número de línea.

   ```csharp
   var isShortLessThenLong = shortValue < longValue;
   ```

4. Haga clic en el editor y pulse **F5**. Al procesar una vela cerrada, la ejecución se detendrá antes de la comparación. A la derecha verá la pila de llamadas y las variables locales.

5. Seleccione `shortValue < longValue` y pulse **Ctrl+Alt+Q** para ver el resultado en la lista de expresiones. Añada `shortValue` y `longValue` por separado para ver ambas medias. Pulse **Enter** tras introducir cada expresión.

6. Pulse **F10**. La variable `isShortLessThenLong` ya contiene el resultado. Pulse **F5** para continuar hasta la siguiente parada.

El valor `true` indica que la media corta está por debajo de la larga. La señal depende de si el resultado ha cambiado desde la vela anterior. En la primera llamada, la estrategia solo guarda el resultado. Si sigue igual, esta regla no genera otra orden.

## Detenerse solo en las velas de interés

Pulse **Shift+F9** en la línea de comparación e introduzca `shortValue < longValue`. La ejecución solo se detendrá cuando la media corta esté por debajo de la larga. Para detectar el cruce, ponga un punto de interrupción en la línea que calcula `direction` dentro de `else if (_isShortLessThenLong != isShortLessThenLong)`.

Pruebe con velas de un minuto de `BTCUSDT@BNBFT` del 1 al 4 de marzo de 2024. En una de las velas obtuvimos `61509.01` para `shortValue` y `61512.90875` para `longValue`. Pase el puntero sobre `<` para ver `true`.

![Pausa en la comparación con las dos medias y el resultado de la expresión](../../../../images/designer-watch-sma-expression.png)

![Designer en pausa en la comparación, con ambas medias y el resultado en la lista de expresiones.](../../../../images/designer-code-debugger.png)

En **Inspección** verá el valor y el tipo de cada expresión. Si cambia un valor, se resalta la fila. Pase el puntero sobre el nuevo valor para ver el anterior.

Haga doble clic en una fila de **Variables locales** para añadirla a **Inspección**. En la lista, pulse **F2** para editar la expresión, **Ctrl+C** para copiar el valor o **Delete** para eliminar la fila.

Pulse **F5** para ir a la línea que asigna `direction`. Pulse **F10** y compruebe que `direction` pasa a valer `Sell`.

Un círculo rojo marca un punto de interrupción. Un punto blanco en el centro indica que tiene una condición. Si el círculo queda vacío durante la depuración, el depurador no ha podido asociarlo a código ejecutable. Muévalo de un comentario o línea en blanco a una instrucción. Pulse **F9** de nuevo para quitarlo.

## Atajos del depurador

Primero haga clic en el editor. Si otro panel de Designer tiene el foco, **F5** puede iniciar una prueba normal. El código es de solo lectura durante la depuración.

| Atajo | Acción |
| --- | --- |
| **F9** | Añadir o quitar un punto de interrupción |
| **Shift+F9** | Definir una condición de interrupción |
| **Ctrl+Alt+Q** | Abrir la lista de expresiones y añadir la selección |
| **F5** | Iniciar o continuar hasta la siguiente parada |
| **F10** | Ejecutar la llamada sin entrar en ella |
| **F11** | Entrar en la llamada |
| **Shift+F11** | Salir del método actual |
| **Shift+F5** | Detener la depuración |
| **Ctrl+Shift+F5** | Reiniciar la depuración |

## Edición del código

| Atajo | Acción |
| --- | --- |
| **Ctrl+G** | Ir a una línea por su número |
| **Ctrl+Space** | Mostrar sugerencias de autocompletado |
| **Ctrl+Shift+Space** | Ver los parámetros de la llamada |
| **F12 / Ctrl+clic** | Ir a la definición |
| **Shift+F12** | Buscar referencias |
| **F2** | Ver una vista previa del cambio de nombre |
| **Ctrl+.** | Mostrar correcciones rápidas |
| **Shift+Alt+F** | Dar formato al documento |
| **Ctrl+Shift+P** | Abrir la paleta de comandos |
| **Ctrl+rueda del ratón** | Cambiar el tamaño de letra |
| **Ctrl+0** | Restablecer el tamaño de letra |

En C#, escriba `foreach` y pulse **Tab** dos veces para insertar un bucle. Use **Tab** para pasar de un campo a otro. Al escribir `}` se aplica formato al bloque. Las sugerencias y correcciones dependen del lenguaje.

## Si la ejecución no se detiene

Consulte la **Lista de errores**. Haga doble clic en un error para ir a la línea correspondiente. Compruebe que la prueba sea local, la fecha final sea posterior a la inicial y el instrumento tenga historial del tipo elegido. Ponga un punto en la primera instrucción de `OnStarted2`. Si se alcanza pero no se llama a `OnProcess`, revise la suscripción a las velas y las fechas.

[Depurar una estrategia en Shell](../../../shell/create_strategy.md)
