# Alertas

Servicio para enviar mensajes desde aplicaciones (como [Designer](../designer.md) o su propio programa personalizado) tanto a canales o grupos privados como públicos en Telegram.

Para configurar:

1. Complete el [proceso de autorización del bot](authorization.md).

2. Cree un canal o grupo (privado o público).

   ![Creación de un canal de Telegram](../../images/telegram-create-channel.png)
   ![Selección del tipo de canal en Telegram](../../images/telegram-channel-type.png)

3. Añada el bot [StockSharpBot](https://t.me/StockSharpBot)

   ![Agregar el bot a Telegram](../../images/telegram-add-bot.png)

4. Hágalo administrador.

   ![Configurar el bot como administrador en Telegram](../../images/telegram-make-admin.png)

5. Permisos necesarios para el funcionamiento correcto.

   ![Permisos para el bot de Telegram](../../images/telegram-bot-permissions.png)

6. Escriba la palabra especial **activate** en el canal o grupo.

   ![Activación del canal en Telegram](../../images/telegram-activate-channel.png)

7. Si todo va bien, recibirá una respuesta.

   ![Confirmación de activación del canal en Telegram](../../images/telegram-channel-activated.png)

El canal que ha creado ya está disponible para sus estrategias y robots de negociación:

  - Al usar [Designer](../designer.md), haga clic en la lista de canales en el panel superior:

  ![Captura de Alertas](../../images/designer-ribbon-channels.png)

  En la ventana que aparece, verá listas de todos los canales y grupos donde ha activado el bot:

  ![Lista de canales en Telegram](../../images/telegram-list-channels.png)

  Al pulsar el botón con el icono de Telegram se enviará un mensaje de prueba. Si se recibe, significa que todo está configurado correctamente.

  ![Envío de un mensaje de prueba desde Designer](../../images/designer-test-message.png)

  *En la tarifa gratuita se añade una línea mencionando el sitio StockSharp. En las tarifas de pago, esta línea se elimina.*

Abra la configuración de una estrategia en vivo y seleccione el canal de notificaciones en los ajustes remotos. Puede asignar un canal de Telegram diferente a cada estrategia.

![Configuración remota en Designer](../../images/designer-remote-settings.png)

- En otros programas, la configuración se realiza de forma similar a [Designer](../designer.md). Por ejemplo, en el programa [Hydra](../hydra.md), puede configurar el registro de errores de descarga de datos de mercado si [Hydra](../hydra.md) se encuentra en un servidor y necesita recibir rápidamente información sobre una conexión no funcional.
- En el caso de [Shell](../shell.md) o [S#](../api.md), puede ver el código que integra sus estrategias con el servicio Telegram.
