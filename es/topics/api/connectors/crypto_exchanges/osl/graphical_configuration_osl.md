# Configuración gráfica de OSL

Para todos los productos [S#](../../../../api.md), la configuración gráfica de la conexión se realiza en la [Ventana de configuración de conexión](../../../graphical_user_interface/connection_settings_window.md).

Seleccione **OSL** en la configuración de conexiones y conéctese. Busque `BTCUSD@OSL` y abra el libro de órdenes.

Deje vacíos los dos campos de credenciales para consultar datos públicos. Al cargar un perfil de OSL Global se conserva su identificador y se dejan en blanco las claves.

- `Key` - clave de API.
- `Secret` - secreto de la API.
- `IsProfessional` (PI) - Por defecto, el conector muestra los pares activos con la marca `retailAvailable`. Para una cuenta de inversor profesional, active `PI` para ver los pares con la marca `piAvailable`. Esta opción no concede permisos de negociación.

## Ver también

[Conectores](../../../connectors.md)

[Configuración gráfica](../../graphical_configuration.md)

[Creación de un conector propio](../../creating_own_connector.md)

[Guardar y cargar configuraciones](../../save_and_load_settings.md)
