# Comparación

![Captura de Comparación](../../../../../../images/designer-comparison-00.png)

El elemento se usa para comparar dos objetos de entrada.

## Conectores de entrada

- **Valor 1** – valores que pueden compararse (por ejemplo, valor numérico, cadena, valor de indicador, etc.).
- **Valor 2** – valores que pueden compararse (por ejemplo, valor numérico, cadena, valor de indicador, etc.).

## Conectores de salida

- **Indicador** – valor de bandera (indica el estado y tiene dos valores: arriba (true) y abajo (false)).

## Parámetros

- **Izquierda** – parámetro cuyo valor se usará en el lado izquierdo de la comparación.
- **Operador** – condición por la que debe comparar los valores pasados.
- **Derecha** – parámetro cuyo valor se usará en el lado derecho de la comparación.

Al cambiar el operador, el nombre del cubo cambia automáticamente al nombre del operador.

## Estado y transición

Para comprobar si la primera media móvil está por encima de la segunda, seleccione `>`. El resultado puede permanecer verdadero durante varias velas. [Cruce](crossing.md) detecta un cambio en su orden relativo. Establezca puntos de interrupción en ambas salidas y compárese la frecuencia con la que cada uno se activa. Una señal ausente y un valor falso tienen significados diferentes.

## Contenido recomendado

[Indicador](indicator.md)
