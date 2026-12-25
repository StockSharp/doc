# Tiempo real

La pestaña **Tiempo real** gestiona las estrategias lanzadas en negociación.

![Captura de Tiempo real](../../../images/shell-real-time-00.png)

Para operar en tiempo real, primero [configure la conexión](../connections_settings.md) y conéctese al mercado.

Pulse el engranaje en la fila de la estrategia, arriba. Abajo a la izquierda aparecen sus parámetros y reglas de riesgo. A la derecha están el gráfico, las estadísticas, las ganancias y pérdidas, las órdenes, las ejecuciones y el seguimiento.

## Primera ejecución en una cuenta de demostración

1. Asegúrese de que se hayan seleccionado futuros y el **Demostración** esté habilitado para la conexión con Binance. En la zona [General](common.md), verifique que los datos de la bolsa hayan llegado.
2. Haga clic en **+**, seleccione **Estrategia SMA** y confirme la selección. Introduzca `BTCUSDT@BNBFT`. Haga clic en el icono de lupa en la celda **Portafolio** y seleccione la cuenta de demo. El nombre de la billetera solo filtra la lista. El modo de operación se configura en las configuraciones de conexión.
3. Revise el volumen, el paso y los límites para este contrato específico. En el ejemplo, el volumen es `0,003`, el intervalo es de 15 minutos y los períodos para las medias móviles son 80 y 30. Antes de comenzar, verifique la posición y las órdenes activas.
4. Haga clic en el triángulo verde. Revise el mensaje de inicio y espere a que aparezcan las velas. Los datos del portafolio en las capturas de pantalla están ocultos.

![SMA en una cuenta de demostración con las velas cargadas](../../../images/shell-live-start-00.png)

Es posible que durante una prueba corta no aparezca ninguna señal. En nuestro ejemplo llegaron velas, pero los contadores de órdenes y operaciones se quedaron en cero. Si se producen operaciones, compruébelas en las pestañas de la estrategia seleccionada y en la [vista general](common.md).

Pulse el cuadrado rojo y compruebe el mensaje de detención. El gráfico seguirá visible. Revise la posición restante y las órdenes activas. Al terminar de trabajar con la bolsa, pulse **Desconectar** por separado.

![Estrategia detenida con la conexión activa](../../../images/shell-live-stop-00.png)

## Botones

| Botón | Qué hace |
|---|---|
| **Actualizar** | vuelve a leer la lista de estrategias |
| **Añadir** | abre la ventana de selección de estrategia |
| **Eliminar** | quita la estrategia seleccionada del área |
| **Iniciar** | inicia la estrategia seleccionada en negociación |
| **Detener** | la detiene |

## Tabla de estrategias

Cada fila es una estrategia. Las columnas muestran su estado y su resultado:

| Columna | Qué muestra |
|---|---|
| **Estado** | Estado de la estrategia y botones de inicio/parada para esta fila |
| **Acción** | Gear abre las configuraciones de esta instancia |
| **En línea** | si la estrategia recibe datos en tiempo real |
| **Negociación** | modo de negociación de la estrategia |
| **Nombre** | nombre dado al añadirla |
| **Cartera**, **Instrumento** | con qué opera |
| **Posición** | posición actual |
| **Cantidad de órdenes**, **Número de operaciones** | cuántas órdenes se han registrado y cuántas operaciones se han realizado |
| **Cambio en P/L**, **P&L (gráfico)** | ganancias y pérdidas y su evolución |
| **Beneficio realizado**, **Beneficio no realizado** | parte cerrada y abierta del resultado |
| **Error** | último error de la estrategia, si lo ha habido |

## Añadir una estrategia

Haga clic en el verde **+** en el panel superior. En la ventana **Plantillas**, seleccione una estrategia predefinida o plantilla de código. El botón **Importar** le permite añadir un [diagrama desde Designer](../run_strategies_from_designer.md). Asigne un nombre claro a la instancia y haga clic en **OK**.

![Plantillas de Shell con C# y Strategy.cs seleccionados](../../../images/shell-code-templates.png)

### ¿Cómo diferenciar entre dos copias de SMA

Primero, realice una comprobación en modo de simulación. Agregue la **Estrategia SMA** dos veces. En la segunda fila, haga clic en el icono de engranaje y cambie el período corto de 30 a 20. Abra el icono de engranaje en la primera fila y verifique que el período permanezca en 30. Es difícil distinguir entre copias con nombres de pestaña idénticos. Es mejor asignarles nombres diferentes desde el inicio.

![Dos instancias de SMA y ajustes de la primera fila](../../../images/shell-instance-settings.png)

Para iniciar una instancia, haga clic en el triángulo verde a la izquierda de su fila. Haga clic en el cuadrado rojo junto a ella para detener esta instancia. Verifique el estado de la segunda fila. Si la conexión está activa, verifique **Órdenes** y **Posiciones** en la [zona compartida](common.md). Detener una estrategia por sí sola no confirma que la posición haya sido cerrada y que todas las órdenes hayan sido canceladas. Después de reconectar, espere a que se reciban nuevos datos para el mismo portafolio.

## Cómo establecer el horario

En los parámetros de la estrategia, seleccione **Horario laboral** y haga clic en el botón elipsis. El programador en **Tiempo real** utiliza UTC. Ten en cuenta la diferencia entre UTC y la hora local.

1. Establezca la fecha final del período en la primera lista y haga clic en **Añadir**. Seleccione el período creado.
2. Bajo la lista adjacente, especifique el inicio y el final del intervalo y haga clic en **Añadir** en los campos de tiempo. En el ejemplo, un día regular dura desde 09:00:00 hasta 17:59:59.
3. Para el lunes reducido, seleccione **Monday** y agréguelo a la lista de días especiales en el período. Haga clic en la nueva fila y en la columna adjunta agregue un tiempo específico entre 10:00:00 y 15:59:59. El grupo derecho permite establecer una excepción para una fecha específica.
4. Haga clic en **OK**. Para verificar, vuelva a abrir la ventana, seleccione un período, luego lunes. Antes de seleccionar la fila, la lista de intervalos está vacía.

![Horario habitual con un intervalo propio para el lunes](../../../images/shell-schedule-00.png)

El scheduler verifica el tiempo cada 30 segundos. Es posible el arranque automático durante el primer minuto del intervalo. Si Shell se abre a las 09:05 mientras el intervalo comienza a las 09:00, este minuto ya ha pasado. Fuera del intervalo de trabajo, el scheduler detiene la estrategia en ejecución. Desmarcar la bandera desactiva estos comandos.

## Contenido recomendado

[Común](common.md)

[Emulación](emulation.md)
