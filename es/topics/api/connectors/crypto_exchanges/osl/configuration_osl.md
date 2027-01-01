# Configuración del conector OSL

Deje vacíos los dos campos de credenciales para consultar datos públicos. Al cargar un perfil de OSL Global se conserva su identificador y se dejan en blanco las claves.

## Parámetros de conexión

- `Key` - clave de API.
- `Secret` - secreto de la API.
- `IsProfessional` (PI) - Por defecto, el conector muestra los pares activos con la marca `retailAvailable`. Para una cuenta de inversor profesional, active `PI` para ver los pares con la marca `piAvailable`. Esta opción no concede permisos de negociación.

OSL no ofrece acceso a la API de negociación a los clientes minoristas ordinarios. Las operaciones de cuenta requieren credenciales de OSL Hong Kong. Las órdenes limitadas y de mercado requieren el permiso `SPOT_TRADE`. Indique la cantidad en unidades del activo base.

## Documentación oficial de la API

- [Acceso a la API](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [Datos en tiempo real (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
