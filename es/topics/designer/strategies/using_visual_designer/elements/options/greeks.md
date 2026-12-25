# Griegas

![Captura de Griegas](../../../../../../images/designer-greek-00.png)

Este bloque se usa para calcular las principales "griegas": Delta, Gamma, Vega, Theta y Rho en el momento actual.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).
- **Precio del activo subyacente** – precio del activo subyacente.
- **Desviación máxima** indica la volatilidad en forma decimal para calcular la prima y las griegas.
- **Prima** – precio de la opción. Con él, el bloque encuentra la volatilidad implícita cuando **Valor** es IV; para los demás valores no es necesario.

### Conectores de salida

- **Resultado** — el indicador seleccionado, premium o volatilidad implícita.

### Parámetros

- **Valor** – puede tomar el tipo de "griega" Delta, Gamma, Vega, Theta o Rho, así como Prima (precio de la opción según el modelo) e IV (volatilidad implícita en porcentaje según la entrada **Prima**), y determina qué valor se emitirá desde el bloque.

## ¿Cómo verificar el delta?

Para calcular la prima y las griegas, introduzca la volatilidad en forma decimal. Por ejemplo, para un 28 % escriba 0,28. Para el cálculo inverso, elija la volatilidad implícita y envíe el precio de la opción a la entrada **Prima**. El resultado se expresa en porcentaje.

Mantenga fijos el instante de cálculo y los demás parámetros del modelo. Parta de un precio del subyacente de 109 960 y calcule las primas a 109 970 y 109 950. Divida la diferencia entre las primas por 20. Compare la aproximación con la delta al precio inicial. En el ejemplo se usa una variación de un punto porcentual para vega y rho, y de un día para theta.

![Selección de una griega para una opción](../../../../../../images/designer-option-greeks.png)

## Véase también

[Black-Scholes](black_scholes.md)
