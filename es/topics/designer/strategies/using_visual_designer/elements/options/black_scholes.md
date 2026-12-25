# Black-Scholes

![Bloque de modelo de opciones Black-Scholes en Designer](../../../../../../images/designer-black-scholes-00.png)

Este bloque se usa para crear un modelo de valoración de opciones.

### Conectores de entrada

- **Opción** – un contrato para el cual se crea un modelo.

### Conectores de salida

- **Modelo** – modelo de valoración (por ejemplo, Black-Scholes).

### Parámetros

- **Modelo de Black** — habilitar para el modelo Black, deshabilitar para el modelo Black-Scholes.

## Cómo seleccionar un modelo y verificar el premium

Envíe un contrato de opción al input **Opción**. Para el modelo de Black-Scholes, desactive la casilla **Modelo de Black**. Para el modelo de Black, active la casilla. Pase la salida **Modelo** al bloque [Griegas](greeks.md).

En este ejemplo, seleccione una opción de compra con un strike de 110 000, elija **Prima** y establezca la desviación estándar en 0,28. Cambie solo el precio del activo subyacente y compara los resultados en el mismo instante de tiempo. Mantenga fija la fecha de valuación y la volatilidad mientras se verifica el modelo.

![Cálculo de la prima en el bloque de griegas](../../../../../../images/designer-option-premium.png)

## Véase también

[Cobertura](hedging.md)
