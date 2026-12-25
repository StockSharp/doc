# Cesta

![Designer cesta Black-Scholes 00](../../../../../../images/designer-black-basket-00.png)

Este bloque se usa para crear un modelo de valoración de opciones.

### Conectores de entrada

- **Opciones** – strikes para los que debe crearse el modelo.

### Conectores de salida

- **Modelo** – modelo de valoración (por ejemplo, Black-Scholes).

### Parámetros

- **Modelo Black** – bandera que indica si se debe crear un modelo Black-Scholes.

![Designer cesta Black-Scholes 01](../../../../../../images/designer-black-basket-01.png)

## ¿Cómo verificar el delta total?

Agregue opciones sobre un mismo instrumento subyacente al carrito. Para la verificación, utilice un punto de cálculo, precios de ejercicio idénticos y volatilidades. Multiplique el delta de cada contrato por su posición, teniendo en cuenta el signo, y sume los resultados. Tenga en cuenta la posición en el instrumento subyacente si este está incluido en el cálculo.

Un timestamp puede corresponder a múltiples actualizaciones. Verifique el estado final tras procesar ambas órdenes revisando las tablas **Operaciones** y **Posiciones**.

![Cálculo de la delta de una cesta de opciones](../../../../../../images/designer-basket-delta.png)

## Véase también

[Black-Scholes](black_scholes.md)
