# OSL Connector Settings

Leave both credential fields blank for public data. Loading an OSL Global profile preserves its ID and leaves the credentials blank.

## Connection parameters

- `Key` - API key.
- `Secret` - API secret.
- `IsProfessional` (PI) - By default, the connector lists active pairs marked `retailAvailable`. Enable `PI` for a professional investor account to list pairs marked `piAvailable`. This setting grants no trading permissions.

OSL does not grant trading API access to general retail clients. Account operations require credentials from OSL Hong Kong. Limit and market orders require `SPOT_TRADE`. Enter the quantity in units of the base asset.

## Official API documentation

- [API access](https://osl.com/reference/introduction)
- [REST v5](https://osl.com/reference/rest-v5-open-api)
- [Streaming data (WebSocket)](https://osl.com/reference/stream-subscrition-api)
- [SPOT_TRADE](https://osl.com/reference/post_api-v5-order)
