# Configuración

[Hydra](../../hydra.md) puede servir datos almacenados a varias aplicaciones. Por ejemplo, en [Designer](../../designer.md) puede [conectar un almacenamiento remoto](../../designer/market_data_storage/getting_started.md) para probar una estrategia con el historial de Hydra. Para desarrollar su propio cliente, consulte la [API](../../api.md) y la [conexión mediante FIX](fix_fast_connectivity.md).

Abra **Servidor → Configuración de red**. Antes de iniciar el servidor por primera vez, elija el protocolo y el método de acceso.

![Servidor → Configuración de red](../../../images/hydra-server-menu.png)

En **General**, configure **Protocolo** y **Autorización**. La imagen muestra SBE con acceso anónimo. Para gestionar sus propias cuentas, elija **Personalizado**. El grupo **Autorización** contiene las opciones de almacenamiento de usuarios.

![Ajustes básicos del servidor con el protocolo y la autorización](../../../images/hydra-server.png)

Abra **Configuraciones avanzadas** y despliegue el grupo del protocolo elegido, SBE o FIX, para indicar la dirección y los parámetros de sesión. Compruebe el directorio de datos y el formato de almacenamiento. Al seleccionar una fila verá su descripción bajo la tabla.

## Límites por solicitud

**Límites** define la cantidad máxima de registros por solicitud. Con un límite de 1000 velas, una solicitud de 1500 devuelve como máximo 1000. Solicite por separado el siguiente tramo del historial. El límite de **Ticks** también se aplica a Level 1. El límite de instrumentos determina el número máximo de resultados de una búsqueda.

![Límites por solicitud y descripción de la fila de instrumentos seleccionada](../../../images/hydra-server-limits.png)

## Usuarios

Pulse **OK** y active **Servidor → Modo de servidor**. Cuando el servidor esté en marcha con autorización mediante cuentas, podrá abrir **Servidor → Usuarios**.

![Usuarios](../../../images/hydra-users.png)

En la parte izquierda de la ventana está la lista de usuarios: **Añadir** crea uno nuevo, **Eliminar** quita el seleccionado y **Guardar** guarda los cambios. A la derecha están el correo y la contraseña del usuario seleccionado, las direcciones desde las que puede conectarse y sus derechos: cada uno se marca con una casilla, y **Seleccionar todo** y **Deseleccionar todo** los marcan o desmarcan todos a la vez.

Mientras el servidor esté en marcha, **Servidor → Suscripciones** mostrará los datos solicitados por cada cliente conectado.
