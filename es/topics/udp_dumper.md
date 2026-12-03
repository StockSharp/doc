# UDP Dumper

**UDPDumper** registra paquetes UDP. Puede usarse para verificar la configuración de red proporcionada por un bróker o una bolsa y para recopilar datos para pruebas posteriores de conectores basados en UDP, como [FAST](api/connectors/common/fast_protocol.md) o SBE.

Instale UDPDumper mediante [Installer](installer.md).

## Configuración y ejecución

1. En el primer inicio, la aplicación muestra lo siguiente:![Captura de UDP Dumper 1](../images/udp-dumper-startup.png)
2. Para añadir flujos de red, agréguelos manualmente o cargue todos los flujos desde los archivos de configuración de la bolsa. Para ello, haga clic en el botón:![Captura de UDP Dumper 2](../images/udp-dumper-add-network-feeds.png)
3. Abre el archivo de configuración de la bolsa. En la ventana de ajustes, selecciona el dialecto y los canales y confirma la importación. ![Captura de UDP Dumper 3](../images/udp-dumper-import-feed-settings.png)
4. Todos los flujos con direcciones IP y configuración de puertos se cargarán desde un archivo:![Captura de UDP Dumper 4](../images/udp-dumper-imported-feeds.png)
5. Seleccione los flujos necesarios y haga clic en el botón de iniciar descarga:![Captura de UDP Dumper 5](../images/udp-dumper-start-capture.png)
6. Si la configuración es correcta, el programa comenzará a recibir datagramas UDP y a escribirlos en disco. La aplicación mostrará el número de bytes recibidos para cada flujo:![Captura de UDP Dumper 6](../images/udp-dumper-received-bytes.png)
7. **UDPDumper** tiene interfaz gráfica. Si necesita ejecutarlo sin interfaz gráfica, por ejemplo en Linux, use **UDPDumper.Console**, la versión de consola multiplataforma.

   La aplicación **UDPDumper.Console** recibe como parámetro la ruta al archivo creado por la versión UI (exactamente la versión UI, y **no una configuración de bolsa**):

   ```cs
   		StockSharp.UdpDumper.Console.exe settings.json
   		
   ```
8. Para probar un conector con los datos recopilados, use el modo de volcado. Para más detalles, consulte [Modo de volcado](api/connectors/common/fast_protocol/dump_mode.md).
