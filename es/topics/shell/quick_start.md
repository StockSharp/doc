# Inicio rápido

Inicie la aplicación instalada o [construya Shell desde el código fuente](installing_shell.md). Para el primer ensayo histórico, la historia local y una estrategia de la distribución son suficientes.

## Ventana principal

Utilice las pestañas de la parte superior para pasar de [General](user_interface/common.md) a [Tiempo real](user_interface/real_time.md) o [Emulación](user_interface/emulation.md). En la parte inferior, abra [Registros](user_interface/log.md) para consultar los mensajes de la estrategia.

![Lista de estrategias, ajustes de la instancia seleccionada y panel de resultados](../../images/shell-run-workspace.png)

Todo lo que Shell escribe (la configuración de la conexión, la disposición de las ventanas, la lista de estrategias, los esquemas importados de Designer y el almacenamiento local de cotizaciones) está en la carpeta `Data` junto al ejecutable.

## Ejecutar una estrategia en datos históricos

1. Abra **Emulación** y haga clic en el verde **+** en el panel superior.
2. Seleccione **Estrategia SMA** y haga clic en **OK**. Cada selección añade una instancia separada.

![Plantillas de Shell con C# y Strategy.cs seleccionados](../../images/shell-code-templates.png)

3. Haga clic en el engranaje en la fila de la nueva estrategia. En el panel **Configuraciones**, abra **Parámetros**. Verifique el instrumento, el portafolio `backtest`, el volumen, el intervalo de la vela y los períodos de la media móvil.
4. En la pestaña **Historia**, especifique el período, el directorio y el formato para los datos guardados. Vuelva a la línea de la estrategia y haga clic en el triángulo verde de la izquierda.
5. Esperar a que finalice el cálculo. En la derecha, abra **Mis operaciones** y verifique la primera operación con la etiqueta del gráfico. Si la lista está vacía, revise [la disponibilidad del historial](user_interface/emulation.md).

Para probar su propia lógica, [elija un modelo de código y comience el depurador](create_strategy.md).

## Conexión

Vaya a la configuración de conexión y seleccione el conector necesario. Cómo configurar una conexión se describe en [Configuración de conexiones](connections_settings.md).

Después pulse **Conectar**. El estado de la conexión se muestra en la barra de estado y junto al botón.

Después de conectarse, en la pestaña [Común](user_interface/common.md) aparecerán las carteras, instrumentos, órdenes y operaciones propias recibidos desde la conexión.

![Shell Común 00](../../images/shell-common-00.png)

## Estrategia en negociación

Vaya a la pestaña [Tiempo real](user_interface/real_time.md).

Para la primera ejecución, use la cuenta de demo. Añada una estrategia mediante **+**, seleccione el instrumento y el portafolio para esta conexión específica. Verifique órdenes abiertas y posición. Ejecute solo la línea requerida. El procedimiento de cierre y la reconciliación de la cuenta se describen en la sección [Tiempo real](user_interface/real_time.md).

## Contenido recomendado

[Común](user_interface/common.md)

[Tiempo real](user_interface/real_time.md)

[Emulación](user_interface/emulation.md)
