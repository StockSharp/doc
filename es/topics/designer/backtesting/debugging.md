# Depuración

Para estrategias en C#, F# y Python, consulte [Depurar código fuente](../strategies/using_code/editor.md). Los pasos siguientes se aplican a las estrategias visuales.

Durante el proceso de prueba de una estrategia, a menudo es necesario comprobar qué datos llegan a la entrada de un cubo concreto o se pasan por su salida. Para ello, [Designer](../../designer.md) incluye el **Depurador**.

![Designer control de depuración 00](../../../images/designer-debug-00.png)

Los botones del depurador se encuentran en la barra de herramientas del diagrama, encima del lienzo. La mayoría de ellos tienen las siguientes teclas: **F9** — añadir un punto de interrupción, **F10** — pasar al siguiente elemento, **F11** — entrar en un elemento compuesto, **Shift+F11** — salir de un elemento compuesto. Para establecer y quitar un punto de interrupción en un conector, se hace clic con el botón derecho sobre el conector. Para reanudar después de una pausa, se utiliza el comando **Continuar** (**F5**) en la pestaña **Prueba histórica**.

Botones del depurador:

- ![Designer control de depuración 01](../../../images/designer-debug-01.png)**Añadir punto de interrupción** – añade un punto de interrupción en el elemento seleccionado. Los elementos a los que se ha añadido un punto de interrupción se resaltan con un borde rojo.
- ![Designer control de depuración 02](../../../images/designer-debug-02.png)**Eliminar punto de interrupción** – elimina un punto de interrupción.
- ![Designer control de depuración 03](../../../images/designer-debug-03.png)**Siguiente elemento** – cuando se activa el punto de interrupción, pasa al siguiente elemento del esquema.
- **Paso a salida** – cuando se activa el punto de interrupción, pasa a la salida del elemento actual; se usa para comprobar los valores pasados en la salida del elemento.
- ![Designer control de depuración 04](../../../images/designer-debug-04.png)**Entrar paso a paso** – cuando se activa el punto de interrupción, entra en el elemento compuesto. Abre automáticamente el esquema del elemento compuesto y se detiene en el elemento al que se transmiten los datos primero.
- ![Designer control de depuración 05](../../../images/designer-debug-05.png)**Salir paso a paso** – cuando se activa el punto de interrupción y se está dentro del elemento compuesto, sale un nivel hacia arriba, donde se usa el elemento compuesto abierto.
- ![Depuración de Designer 06](../../../images/designer-debug-06.png) **Continuar** reanuda la ejecución hasta el siguiente punto de interrupción. Antes de iniciar la prueba se muestra **Inicio**.

## Encontrar la rama incorrecta

Comience en la salida del bloque de vela. Revise la marca de tiempo y el instrumento. Inspeccione ambos entradas del bloque de comparación, anote los valores superior e inferior y calcule el resultado a mano. Si la condición se activa en dirección opuesta, verifique el orden de las conexiones.

Pausar el cálculo, corregir la rama y reiniciar el mismo intervalo. El comando **Continuar** tras una pausa conserva los datos acumulados del ensayo histórico actual.

![Valor de la vela en un punto de interrupción del esquema](../../../images/designer-debug-socket.png)

## Contenido recomendado

[Puntos de interrupción](debugging/break_points.md)
