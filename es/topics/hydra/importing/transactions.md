# Transacciones

Para importar sus transacciones, debe seleccionar **Importar \=\> Transacciones propias** en el menú principal de la aplicación.

![Captura de Transacciones](../../../images/hydra-import-executions.png)

## Proceso de importación de sus transacciones

1. Ejecute **Configuración de importación CSV**.

   Consulte la importación de [Velas](candles.md).
2. Configure los parámetros de importación para los campos de [S#](../../api.md).

   Consulte la importación de [Velas](candles.md).
3. Para previsualizar los datos, haga clic en el botón **Vista previa**.
4. Haga clic en el botón **Importar**.

## Asignar una orden a su ejecución

Asigne por separado el precio y el volumen de la orden y los de la operación. En el ejemplo, tres filas corresponden al mismo número de orden. Solo la segunda contiene una ejecución. Al cancelar el resto cambia el identificador de la transacción. Para calcular la cantidad comprada, sume los volúmenes ejecutados con distintos números de operación.

![Registro de la orden, ejecución parcial y cancelación del resto](../../../images/hydra-import-execution.png)

Para verificar [posición](../working_with_data/view_and_export/positions.md), seleccione el mismo portafolio, instrumento y fecha. Un valor actual vacío significa que no fue pasado en esta fila. Un cero explícito significa que la posición se convirtió en cero.
