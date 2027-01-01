# OSL

El conector **OSL** da acceso al mercado al contado de OSL Hong Kong ProTrade. Seleccione `BTCUSD@OSL` o `BTCHKD@OSL` para consultar datos públicos sin claves de API.

Por WebSocket se reciben las cotizaciones, las operaciones y las instantáneas del libro de órdenes con hasta 15 niveles por lado. El conector utiliza REST para consultar instrumentos y velas, enviar órdenes y cancelarlas. Los cambios de saldo, el estado de las órdenes y las ejecuciones propias llegan por WebSocket.

OSL no ofrece acceso a la API de negociación a los clientes minoristas ordinarios. Las operaciones de cuenta requieren credenciales de OSL Hong Kong. Las órdenes limitadas y de mercado requieren el permiso `SPOT_TRADE`. Indique la cantidad en unidades del activo base.

## Ver también

[Conectores](../../connectors.md)

[Configuración gráfica](../graphical_configuration.md)

[Guardar y cargar configuraciones](../save_and_load_settings.md)

[Creación de un conector propio](../creating_own_connector.md)

[Órdenes](../../orders_management.md)

[Crear una nueva orden](../../orders_management/create_new_order.md)
