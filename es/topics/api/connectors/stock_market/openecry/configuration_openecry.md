# Configuración OpenECry

El mecanismo de interacción se muestra en esta figura: 

![Captura de Configuración OpenECry](../../../../../images/oec-trader.png)

Como se ve en la figura, [OpenECryMessageAdapter](xref:StockSharp.OpenECry.OpenECryMessageAdapter) se comunica con el servidor OEC mediante [GainFutures API](https://gainfutures.com/gainfuturesapi). El uso de [GainFutures API](https://gainfutures.com/gainfuturesapi) no requiere un terminal OEC Trader en funcionamiento.

Para trabajar con un conector, debe especificar **usuario** y **contraseña**. **usuario** y **contraseña** los proporciona el bróker. Para obtener acceso API, se recomienda contactar con el bróker.
