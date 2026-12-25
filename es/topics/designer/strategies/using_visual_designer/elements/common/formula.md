# Fórmula

![Captura de Fórmula](../../../../../../images/designer-universal-formula-00.png)

El cubo se usa para calcular una fórmula matemática con un número arbitrario de argumentos. Puede elegir una fórmula de la lista disponible o escribir la suya propia. Al escribir una fórmula propia, el número de conectores de entrada se determina automáticamente.

## Conectores de entrada

- **Valor** – valor con el que se pueden realizar operaciones matemáticas (por ejemplo, número o indicador). El número de valores de entrada depende de la fórmula.

## Conectores de salida

- **Resultado** – valor calculado de la fórmula matemática.

## Parámetros

- **Fórmula** – conjunto predefinido de fórmulas matemáticas.

Junto con los operadores matemáticos estándar, puede usar las siguientes funciones:

- **abs(a)** - devuelve el valor absoluto de un número.
- **acos(a)** - devuelve el ángulo cuyo coseno es igual al número especificado.
- **asin(a)** - devuelve el ángulo cuyo seno es igual al número especificado.
- **atan(a)** - devuelve el ángulo cuya tangente es igual al número especificado.
- **ceiling(a)** - devuelve el entero más pequeño que es mayor o igual que un número especificado.
- **cos(a)** - devuelve el coseno del ángulo especificado.
- **exp(a)** - devuelve el valor de **e** elevado a la potencia especificada.
- **floor(a)** - devuelve el entero más grande que es menor o igual que el número especificado.
- **log(a)** - devuelve el logaritmo natural (con base **e**) del número especificado.
- **log10(a)** - devuelve el logaritmo en base 10 del número especificado.
- **max(a, b)** - devuelve el mayor de dos números decimales.
- **min(a, b)** - devuelve el menor de dos números decimales.
- **pow(a, b)** - devuelve el número especificado elevado a la potencia especificada.
- **sign(a)** - devuelve un entero que indica el signo del número especificado.
- **sin(a)** - devuelve el seno del ángulo especificado.
- **sqrt(a)** - devuelve la raíz cuadrada del número especificado.
- **tan(a)** - devuelve la tangente del ángulo especificado.
- **truncate(a)** - calcula la parte entera del número especificado.

## Rango de vela y superación de umbral

Lea `HighPrice` y `LowPrice` de la misma vela. Conecte el alto al entrada `a` y el bajo al `b`. Verifique tres resultados diferentes.

| ¿Qué aprender | Expresión |
|---|---|
| Tamaño del rango | `a - b` |
| ¿Se supera el umbral? | `a - b > 2` |
| Cantidad excesiva bajo la misma selección | `a - b - 2` |

Si cambia el umbral a 1,50, escriba `1.5` en las expresiones. Actualice tanto la condición como el cálculo del exceso. Una comparación estricta devuelve falso para una vela exactamente en el umbral.

![Máximo y mínimo de la misma vela en la fórmula](../../../../../../images/designer-range-formula.png)

## Contenido recomendado

[Indicador](indicator.md)
