# Configuración de conexiones

## Pruebe la conexión en una cuenta de demo

Para probar la conexión, abra la pestaña **Común**, haga clic en la flecha junto a **Conectar** y elija **Configuración de conexión**. Agregue **Binance**, active **Demostración** y seleccione solo **Futuros**. Abrir el enlace de la cuenta de demostración y activar el modo de demostración son acciones separadas. Una fuente de datos históricos no puede probar una conexión de negociación.

Haga clic en **Verificar** cuando los campos estén vacíos. Debajo del formulario, aparecerán los nombres de los parámetros faltantes. Ingrese la clave y el secreto específicos para el entorno de demostración y verifique nuevamente. Guarde los parámetros y haga clic en **Conectar** por separado. Revise el estado en la parte inferior de la ventana y la aparición del comando **Desconectar**. No es necesario ejecutar la estrategia para verificar la conexión.

![Mercado de futuros de Binance seleccionado en Designer](../../images/designer-demo-sections.png)

1. Al hacer clic en la flecha junto al botón **Conectar** ![Designer Barra de herramientas de acceso rápido 00](../../images/designer-quick-access-toolbar-00.png), aparece el botón **Configuración de conexión**:

![Designer Configuración de conexión 00](../../images/designer-connection-settings-00.png)

2. Al hacer clic en el botón **Configuración de conexión**, se abre la ventana **Configuración de conexión**, que está dividida en 3 áreas:

![Designer Configuración de conexión 01](../../images/designer-connection-settings-01.png)

3. Al hacer clic en el botón ![Designer Configuración de conexión 02](../../images/designer-connection-settings-02.png), se activa la lista desplegable de conectores compatibles. Los conectores seleccionados se muestran en el área n.º 1. El botón ![Designer Configuración de conexión 03](../../images/designer-connection-settings-03.png) elimina el conector seleccionado. En la primera columna del área 1, marque los conectores que desea iniciar al hacer clic en **Conectar** ![Designer Configuración de conexión 04](../../images/designer-connection-settings-04.png).

Los campos **Datos de mercado** y **Operaciones** muestran si el conector admite datos de mercado y trabajo con órdenes.

4. Cuando se selecciona la casilla **Conexión automática**, la conexión se conecta automáticamente al iniciar [Designer](../designer.md).

5. El área 2 muestra la configuración del conector seleccionado. Consulte las opciones disponibles en [Configuración de conectores](connections_settings/connectors_settings.md).

  > [!IMPORTANT]
  > **Configuración avanzada** se necesitan en casos especiales y no se recomienda modificarlos.

6. Haz clic en **Verificar** para comprobar el conector seleccionado. El resultado aparece en la parte inferior de la ventana de configuración de conexión.

![Designer Configuración de conexión 10](../../images/designer-connection-settings-10.png)

7. El área 3 enumera los tipos de mensajes que el conector puede recibir o enviar. Marque las casillas de los tipos que necesite.

![Designer Configuración de conexión 11](../../images/designer-connection-settings-11.png)

8. Al hacer clic en el botón **Configuración de red**, se abrirá la ventana **Configuración del servidor proxy**:

![Designer Configuración de conexión 13](../../images/designer-connection-settings-13.png)

## Contenido recomendado

[Panel de estrategias](live_execution/strategies_dashboard.md)
