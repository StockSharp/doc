# Gráfico de posiciones

![Designer opciones del gráfico de posiciones 00](../../../../../../images/designer-graph-options-positions-00.png)

El cubo se usa para mostrar el **Gráfico de posiciones de opciones**.

Para mostrar el **Gráfico de posiciones de opciones**, debe añadir el componente gráfico **Gráfico de posiciones de opciones**.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).
- **Precio del activo subyacente** - precio del activo subyacente.

![Designer opciones del gráfico de posiciones 01](../../../../../../images/designer-graph-options-positions-01.png)

![Designer opciones del gráfico de posiciones 02](../../../../../../images/designer-graph-options-positions-02.png)

## Valuación actual y pago en vencimiento

Pase la cesta de opciones y el precio actual del futuro al bloque **Posiciones (opciones)**. Antes de iniciar la prueba, añada el componente gráfico del mismo nombre. En el ejemplo se utiliza una opción de venta con precio de ejercicio de 105 000 y una opción de compra con precio de ejercicio de 110 000.

Compare los puntos bajo la primera estratificación, entre estratificaciones, y por encima de la segunda estratificación. En la fecha de vencimiento, el valor intrínseco de ambas opciones entre las estratificaciones es cero. Al evaluar el resultado de la posición, considere los premios pagados. Para la valoración actual, se tiene en cuenta el tiempo restante.

![Dos curvas de posición según el precio del subyacente](../../../../../../images/designer-option-profile.png)

## Contenido recomendado

[Black-Scholes](black_scholes.md)
