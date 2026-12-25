# Operaciones tick

El componente **Flujo de operaciones** muestra las operaciones individuales recibidas a través de las suscripciones de la estrategia. La estrategia determina a qué instrumentos se suscribe.

![Designer Operaciones de la cinta](../../../../images/designer-tape-trades.png)

## ¿Cómo diferenciar su operación de una operación en el mercado?

Compare la **Cinta de operaciones** con la tabla **Operaciones**. En la primera, busque eventos del mercado por instrumento. En la segunda, encuentre ejecuciones de estrategia y su asociación con números de órdenes. Para verificar el flujo de datos, asegúrese de que la estrategia esté suscrita a los ticks. Una suscripción al libro de órdenes proporciona actualizaciones sobre cambios de órdenes en niveles de precio, pero por sí sola no rellena el flujo de ticks.

![Ejecución propia con el número de orden](../../../../images/designer-own-execution.png)
