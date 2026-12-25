# Cobertura

> [!NOTE]
> Esta página documenta un bloque de versiones anteriores que la paleta actual de Designer omite.

El cubo se usa para cubrir posiciones en opciones.

### Conectores de entrada

- **Modelo** – modelo de cálculo (por ejemplo, Black-Scholes).
- **Instrumento** – instrumento, el activo subyacente.
- **Volumen** - valor numérico del volumen.
- **Posición por activo subyacente** – posición por el activo subyacente.
- **Indicador** – señal (bandera) que inicia el proceso de cobertura.

### Conectores de salida

- **Orden** – orden registrada que puede usarse para obtener sus operaciones usando el elemento **Operaciones por orden** y mostrarlas en el gráfico usando el cubo **Panel de gráfico**.

### Parámetros

- **Tipo de cobertura** - tipo de cobertura; puede tomar los valores Delta, Gamma, Vega, Theta o Rho.

## ¿Cómo verificar un diagrama antiguo

Comience con el [cesta](basket.md) y el cálculo del delta en la paleta actual. Utilice una sola instantánea para comparar los valores después de cada ejecución y después de la segunda operación. Calcular el riesgo por sí solo no envía una orden de futuros para hedge. Al migrar el diagrama, pruebe la lógica de decisión, el límite de volumen y la confirmación de ejecución de forma independiente en el emulador local.

## Contenido recomendado

[Cotización de opciones](options_quoting.md)
