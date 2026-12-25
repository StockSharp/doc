# Mesa de opciones

![Designer panel de opciones 00](../../../../../../images/designer-options-board-00.png)

El cubo se usa para mostrar el option desk.

Para mostrar el **Panel de opciones**, debe añadir el componente gráfico **Panel de opciones**.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).

![Designer panel de opciones 01](../../../../../../images/designer-options-board-01.png)

![Designer panel de opciones 02](../../../../../../images/designer-options-board-02.png)

## Cadena de opciones para una sola estrategia

Pase las [opciones](strikes.md) seleccionadas al carrito y conecte el tablero. Antes del arranque, agregue el componente gráfico correspondiente. Una vez recibida la lista, el propio tablero solicita datos para sus instrumentos.

Para un mismo precio de ejercicio, calcule por separado el diferencial de la opción de compra y el de la opción de venta. Reste el precio comprador del precio vendedor. En el ejemplo se obtienen 380 y 320, respectivamente. Limite la lista de entrada a opciones de compra y compruebe que la parte de opciones de venta quede vacía.

![Cotizaciones de opciones de compra y venta en la cadena de opciones](../../../../../../images/designer-option-desk.png)

## Contenido recomendado

[Gráfico de posiciones](chart_positions.md)
