# Libro IV

![Designer Volatilidad implícita en el libro de órdenes 00](../../../../../../images/designer-order-book-implied-volatility-00.png)

El cubo se usa para calcular un libro de órdenes de volatilidad implícita.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).
- **Libro de órdenes** – libro de órdenes.

### Conectores de salida

- **Libro de órdenes** - valores del libro de órdenes de volatilidad implícita.

## Si falta parte de los niveles

Usted necesita el libro de órdenes de la opción en sí, el modelo y el precio actual del activo subyacente. Verifique que la última operación en el activo subyacente haya llegado, que el precio en el nivel seleccionado sea aceptable y que la fecha de vencimiento aún no haya pasado. La ausencia de un resultado para un precio específico no implica nula volatilidad.

Compara los valores antes de redondear. Por ejemplo, 28,65486% y 28,65511% difieren en menos de 0,01 punto porcentual, aunque pueden aparecer como 28,65 y 28,66 en la pantalla.

![Conversión de las cotizaciones de opciones en volatilidad implícita](../../../../../../images/designer-option-depth-input.png)

## Contenido recomendado

[Mesa de opciones](option_desk.md)
