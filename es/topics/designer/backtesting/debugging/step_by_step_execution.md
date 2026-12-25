# Ejecución paso a paso

Para iniciar la ejecución paso a paso, coloque un punto de interrupción en el elemento donde la ejecución debe detenerse primero. Después de que [Designer](../../../designer.md) se detenga en ese elemento, haga clic en el botón ![Designer control de depuración 03](../../../../images/designer-debug-03.png)**Siguiente elemento**. Designer pasará de un elemento al siguiente y mostrará cómo se ejecuta la estrategia paso a paso.

Para entrar en un **Elemento compuesto**, espere hasta que la ejecución paso a paso lo alcance y haga clic en ![Designer control de depuración 04](../../../../images/designer-debug-04.png)**Entrar paso a paso**. El siguiente paso se ejecutará dentro del **Elemento compuesto**. Para salir del **Elemento compuesto**, haga clic en ![Designer control de depuración 05](../../../../images/designer-debug-05.png)**Salir paso a paso**.

## Revise cómo se ramifican los diagramas

Establezca un punto de interrupción en la salida del origen de la vela conectado a ambos SMAs. Cuando la ejecución se pause, verifique cuál bloque está resaltado. Realice un paso y observe cómo la ejecución se mueve al indicador.

![Un paso de la salida de velas a la SMA 10](../../../../images/designer-step-to-indicator.png)

Siga avanzando hasta que vea que se ejecuta la segunda rama. Recibir una vela no significa necesariamente que el indicador esté listo. Por ejemplo, una SMA de 80 necesita 80 valores para tener una ventana completa.

## Revise el orden de evaluación

En un punto de interrupción, anote ambos precios y el resultado de la comparación. Avance un paso y verifique cuál de las entradas recibió el resultado. La próxima vez que alcance el punto de interrupción, compara la marca de tiempo de la vela con la anterior. Varios pasos pueden procesar la misma vela.

## Contenido recomendado

[Optimización](../../optimization/brute_force.md)
