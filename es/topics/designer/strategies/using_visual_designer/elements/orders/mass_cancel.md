# Cancelaciones masivas de órdenes

![Captura de Cancelaciones masivas de órdenes](../../../../../../images/designer-mass-cancellations-00.png)

Este bloque se usa para cancelar todas las órdenes de un instrumento.

### Conectores de entrada

- **Activador** - señal que determina el momento en que es necesario cancelar órdenes.
- **Cartera** – cartera para la que deben cancelarse todas las órdenes.
- **Instrumento** – instrumento para el que deben cancelarse todas las órdenes.

### Conectores de salida

- **Resultado** - bandera que señala el éxito de la operación.

### Parámetros

- **Dirección** – dirección de las órdenes que se cancelan (compra o venta), actúa como señal de cancelación para la orden.

## Ver filtrado por lado de la orden

Cree órdenes de compra y venta activas a partir de una estrategia en el emulador. Seleccione únicamente órdenes de compra. Hasta que la estrategia se detenga, compara los estados de ambas filas. La orden de venta debe permanecer activa. Verifique sus órdenes dentro de los instrumentos y portafolio seleccionados.

Vuelva a solicitar la cancelación de las órdenes de venta con dos órdenes de compra activas. La respuesta puede ser positiva aunque no haya órdenes que coincidan. Compare la tabla antes y después para saber cuántas órdenes se cancelaron. Si se rechaza la cancelación, la respuesta será negativa.

![Filtro por sentido antes de cancelar un grupo de órdenes](../../../../../../images/designer-cancel-side.png)

## Véase también

[Registro de orden](register.md)
