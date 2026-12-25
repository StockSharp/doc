# Cotización de opciones

![Captura de Cotización de opciones](../../../../../../images/designer-quoting-00.png)

El cubo se usa para cotizar opciones según los parámetros especificados.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).
- **Volumen** - volumen de cotización.

### Conectores de salida

- **Orden** - orden registrada que puede usarse para obtener sus operaciones usando el elemento **Operaciones** por orden y mostrarlas en el gráfico con el cubo **Panel de gráfico**.

### Parámetros

- **Cotización** - parámetro por el que se realizará la cotización. Puede tomar los valores **Volatilidad** (el volumen de cotización seguirá los límites de volatilidad especificados) o **Precio teórico** (el volumen de cotización seguirá los límites especificados del precio teórico).
- **Dirección** - la dirección de cotización puede tomar los valores compra y venta.
- **Mínimo** – valor mínimo de volatilidad o precio teórico.
- **Máximo** - valor máximo de volatilidad o precio teórico.

## Cómo verificar los límites de cotización en el emulador

En una prueba offline con datos históricos, seleccione `RIM5@FORTS` como el instrumento subyacente. Pase el modelo y el volumen de la opción al bloque de cotización. Revise la tabla de órdenes para confirmar que la orden corresponda a la opción.

Para verificar, establezca dos desviaciones de precio respecto al precio teórico, por ejemplo −600 y −540 puntos. Para cada cambio de precio, compara el nuevo rango con el estado actual de la orden existente. Revise separadamente su reubicación y su propia ejecución.

![Conexiones y ajustes del bloque de cotización de opciones](../../../../../../images/designer-option-quote.png)

## Contenido recomendado

[Precios de ejercicio](strikes.md)
