# Lenguajes de programación

La [guía del editor y el depurador](using_code/editor.md) explica cómo ejecutar una estrategia paso a paso con datos históricos e inspeccionar sus variables.

[Designer](../../designer.md) admite tres lenguajes de programación para crear estrategias de negociación:

- [C#](using_code/csharp.md)
- [F#](using_code/fsharp.md)
- [Python](using_code/python.md)

Hay ejemplos extensos de estrategias en C# y Python disponibles en la [carpeta AlgoTrading API](https://github.com/StockSharp/AlgoTrading/tree/main/API). Todos funcionan con [Designer](../../designer.md).

## C#

C# es el lenguaje principal para desarrollar estrategias de negociación. Todos los componentes, ejemplos y código central están escritos en C#. C# proporciona acceso completo a toda la arquitectura de la plataforma [S#](../../api.md).

## F#

F# es un lenguaje de programación funcional de Microsoft. Las estrategias de negociación en F# tienen acceso completo a todas las capacidades de la API y pueden usarse tanto para pruebas como para la negociación en vivo.

## Python

La integración con Python permite escribir estrategias de negociación usando el lenguaje de programación Python, facilitando el trabajo con la plataforma a los desarrolladores de Python.

## Alimentar varios bloques desde una fuente de vela

En cada idioma puede crear su propio elemento, compilarlo y conectarlo con la salida **Velas** en el diagrama. Elija un ejemplo basado en la tarea.

- [C#](using_code/csharp/creating_your_own_cube.md) — enviar el valor a uno de dos salidas y comprobar umbral diferentes en dos instantes.
- [F#](using_code/fsharp/creating_your_own_cube.md) — envíe el tamaño del cuerpo de la vela solo en caso de cumplimiento de la condición.
- [Python](using_code/python/creating_your_own_cube.md) — obtenga el precio de cierre y verifíquelo en el depurador.

Antes de comenzar, verifique el tipo de entrada. Para calcular el cuerpo de la vela, el bloque requiere ambos precios, por lo que debe conectar una vela completa a él.
