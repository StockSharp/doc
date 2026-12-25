# Primeros pasos

Como ejemplo, se considerará la estrategia SMA.

Para ejecutar la prueba sobre historial, debe seleccionar una estrategia cuyo esquema se probará sobre datos históricos. La estrategia se selecciona en el panel [Esquemas](../user_interface/schemas.md), dentro de la carpeta de estrategias, haciendo doble clic en la estrategia de interés.

Antes de probar, cargue los datos de mercado (instrumentos, velas, operaciones tick y\/o libros de órdenes). Esto se describe en [Almacenamiento de datos de mercado](../market_data_storage.md).

Al cambiar a la pestaña con una estrategia, la pestaña **Backtest** se abre automáticamente en la **Cinta**. En ella defina el período de prueba (**De** y **Hasta**), seleccione el instrumento en el campo **Instrumento** y, en los campos **Almacenamiento** y **Formato**, el almacenamiento de datos de mercado ([Almacenamiento de datos de mercado](../market_data_storage.md)) y el formato en que está escrito.

En el ejemplo con la estrategia SMA se usan los siguientes parámetros:

1. Instrumento BTCUSDT@BNBFT
2. Período del 01.03.2024 al 31.03.2024
3. Almacenamiento en el que se han cargado las velas de este instrumento para este período
4. Formato de almacenamiento **Binario**

La propia estrategia construye dos medias móviles sobre velas de cinco minutos — **SMA 10** y **SMA 80** — y opera con el volumen que fija el cubo **Vol = 1** del esquema.

![Designer Ejemplo de pruebas históricas 00](../../../images/designer-example-of-backtesting-00.png)

Después de configurar todos los parámetros requeridos, inicie la prueba de la estrategia haciendo clic en el botón ![Designer Interfaz de pruebas históricas 01](../../../images/designer-interface-backtesting-01.png).

Durante la prueba o después de ella, puede ver gráficos y tablas con la información de la prueba.

![Designer Ejemplo de pruebas históricas 02](../../../images/designer-example-of-backtesting-02.png)

El gráfico muestra que las operaciones se realizan en la intersección de las medias móviles, tal como está previsto por la estrategia.

![Designer Ejemplo de pruebas históricas 03](../../../images/designer-example-of-backtesting-03.png)

En el **Gráfico de posiciones** se ve que la posición de la estrategia pasa entre 0 y 1: la estrategia compra cuando la media corta cruza la larga de abajo hacia arriba y cierra la posición en el cruce inverso.

![Designer Ejemplo de pruebas históricas 04](../../../images/designer-example-of-backtesting-04.png)

El gráfico **P\/L** muestra cómo cambiaron las ganancias y pérdidas de la estrategia durante la prueba, así como la comisión.

## Cómo comparar dos ejecuciones

Corrija el período, la serie, el instrumento y el volumen inicial. Registre la hora y el precio de la primera ejecución, el número de operaciones y la posición al final del ensayo histórico. Cambie solo el período de la media móvil corta. Espere la finalización del segundo ensayo histórico y compara las mismas métricas.

En el gráfico, primero encuentre la vela en la que las líneas han cambiado su posición relativa. Luego, en la tabla de operaciones, localice la primera ejecución después de la señal. Basándose en un solo punto de intersección, es imposible determinar ni el precio real de entrada ni el resultado de la segunda ejecución.

## Comparar dos periodos de media móvil

Ejecutar el **Sma** en datos de nivel minuto `SBER@MICEX` para el 2 de diciembre de 2021, con períodos 10 y 80. Para la fuente de cinco minutos, marcar las casillas **Solo formados** y **Marco de tiempo más pequeño**. Registrar el momento del corte, el precio de ejecución y la posición restante.

Cambia solo 10 por 5. En el tutorial, ambos ensayos históricos terminan con una posición de +1. Con un volumen de 1 y comisión cero, los resultados son 1,63 y 1,24 respectivamente. Para verificarlo, vuelve el período a 10 y vuelve a ejecutar la prueba. Cuando [exportar](../export_import/export.md), también guarda las condiciones de simulación si deseas reproducir los resultados en otra aplicación.

![Cruce de dos medias móviles en el periodo elegido](../../../images/designer-sma-comparison.png)

## Contenido recomendado

[Ejecución en vivo](../live_execution/getting_started.md)
