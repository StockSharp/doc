# Ejecutar estrategias desde Designer

[Shell](../shell.md) puede ejecutar estrategias creadas en [Designer](../designer.md) y exportadas mediante [Exportación de estrategias](../designer/export_import/export.md). Para ello no hace falta escribir código: el esquema lo ejecuta el mismo motor que en Designer.

## Importación

Primero, abra [Simulación](user_interface/emulation.md), haga clic en el verde **+** en el panel superior, y seleccione **Importar** en la ventana **Plantillas**.

![Plantillas de Shell con C# y Strategy.cs seleccionados](../../images/shell-code-templates.png)

Seleccione el archivo del esquema exportado desde Designer. Aparecerá en la lista junto a las estrategias incluidas, con el nombre que tenía en Designer. Junto a la lista se muestra cómo ha terminado la importación: esquema importado, importación cancelada o importación fallida con la causa.

![Esquema de dos medias importado de Designer junto a las estrategias integradas](../../images/shell-designer-import-00.png)

Los diagramas importados se guardan en el directorio de datos de Shell y permanecen en la lista tras el reinicio. Para volver a ejecutar un diagrama, seleccione el diagrama ya añadido.

Si, después de volver a importar, se indica que la estrategia ya está registrada, haga doble clic en la fila existente. En caso de error al cargar, lea el mensaje de error completo. Para bloques personalizados y elementos compuestos, verifique que sus tipos y dependencias estén disponibles para el ensamblado de recepción. Es conveniente volver a importar en un perfil limpio donde no estén presentes sus plantillas anteriores.

## Inicio

Ejecute el diagrama como una estrategia integrada. Selecciónelo y haga clic en **OK**. En la pestaña **Parámetros**, especifique el instrumento, la cartera, el volumen y los parámetros del diagrama. Pulse **Inicio**.

En el área [Emulación](user_interface/emulation.md), el esquema se ejecuta sobre historial y da las mismas estadísticas, el mismo gráfico y las mismas listas de órdenes y operaciones que cualquier otra estrategia.

## Ejemplo de verificación

En el ejemplo para `Designer_Sma`, se selecciona `BTCUSDT@BNBFT`, el portafolio `backtest` y un volumen de 1. Desde el diagrama, se obtienen velas de cinco minutos y períodos de 10 y 80. Estos valores son diferentes a los utilizados en la estrategia SMA integrada en [la primera prueba](user_interface/emulation.md).

Antes de la comparación, establezca el mismo paso de precio para el instrumento en ambos programas. En este ejemplo, el paso es 0,01. Guarde los parámetros y réstalos. Verifique dos campos: el total **Volumen** y el parámetro del diagrama `Vol`. Ambos deben permanecer en 1.

![Volumen del esquema igual a uno y ejecuciones correspondientes](../../images/shell-scheme-volume.png)

Abra **Mis operaciones** y compara las primeras ejecuciones con el diagrama original. En la captura de pantalla, la hora es hora de Moscú. La primera compra a las 21:21 corresponde a 18:21 UTC.

| Hora UTC | Operación | Precio | Volumen en Designer | Volumen en Shell |
| --- | --- | ---: | ---: | ---: |
| 01.03.2024 18:21 | Compra | 61 990,60 | 1 | 1 |
| 02.03.2024 00:26 | Vender | 62 396,78 | 1 | 1 |

Compare el mismo intervalo. Del 1 de marzo al 00:00 UTC del 31 de marzo en el diagrama original y en dos ejecuciones de Shell, todas las 180 operaciones coincidieron en tiempo, dirección, precio y volumen. Si se habilita todo el 31 de marzo en Designer, aparecerán cinco operaciones adicionales al final de la lista.

En caso de discrepancias, mantenga la estrategia en modo de emulación. Si el perfil anterior ya contiene un volumen de 10, aunque el autor del diagrama especificó 1, corrija dicho valor según el diagrama original y vuelva a ejecutar la prueba. El número de operaciones en volúmenes diferentes puede coincidir.

## Contenido recomendado

[Crear estrategia](create_strategy.md)

[Tiempo real](user_interface/real_time.md)
