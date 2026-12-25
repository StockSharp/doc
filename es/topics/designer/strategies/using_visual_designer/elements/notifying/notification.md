# Notificación

![Captura de Notificación](../../../../../../images/designer-notice-00.png)

Bloque envía una notificación cuando los datos llegan a su conector de entrada. El valor se convierte en una cadena mediante `ToString`. Usted puede conectar una [Variable](../data_sources/variable.md) para enviar un texto constante, adjuntar flujos de operaciones o velas para obtener sus descripciones, o utilizar los bloques [Formateador de cadenas](string_format.md) y [Concatenación de cadenas](string_concat.md) para preparar un mensaje personalizado.

### Conectores de entrada

- **Mensaje** - datos que se enviarán. Se acepta cualquier valor y se convierte en cadena.

### Parámetros

- **Tipo** - cómo enviar el mensaje: con un sonido, en una ventana emergente, en un archivo de registro o a Telegram. Los métodos se describen en la sección [Notificaciones](../../../../../terminal/notifications.md).
- **Telegram** - canal usado para notificaciones de Telegram.
- **Encabezado** - encabezado del mensaje.

## Prueba de notificaciones sobre datos históricos

Para pruebas locales, seleccione un registro de entrada y establezca un encabezado reconocible, por ejemplo **Control de ticks**. Abra **Registros** y active las advertencias. Compare la marca de tiempo del registro con la marca de tiempo del evento de mercado dentro del mensaje. Los registros anteriores se mantienen en las reiniciaciones siguientes.

Para ver un mensaje en lugar de una notificación por cada tick, omita el disparador mediante [Bandera](../common/flag.md). La activación de la condición puede verificarse revisando la entrada del registro. El envío externo no se verifica mediante esta prueba.

![Envío de una notificación desde el esquema](../../../../../../images/designer-alert-log.png)

## Contenido recomendado

[Formato de cadena](string_format.md)
[Concatenación de cadenas](string_concat.md)
[Notificaciones](../../../../../terminal/notifications.md)
