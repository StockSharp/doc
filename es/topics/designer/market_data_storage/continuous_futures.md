# Futuros continuos

En **Datos del mercado**, cree un instrumento continuo. En la pestaña **Expiración**, agregue contratos en orden y configure el tiempo de reajuste para cada uno. Verifique la zona horaria del mercado.

Para la frontera del 25 de septiembre de 2026, a las 08:00:00 UTC, una vela que comienza a las 08:00 pertenece al contrato de septiembre. A las 08:05, ya se está utilizando el contrato de diciembre. Si la frontera se mueve a 07:59:59, la vela a las 08:00 caerá dentro de la parte de diciembre. Asocie el precio con la vela del contrato original. Una brecha en la frontera puede explicarse por el propio enlazado de contratos.

Véase también [Futuros continuos en Hydra](../../hydra/instruments_and_boards/continuous_futures.md).

![Dos contratos de futuros en orden de vencimiento](../../../images/designer-rollover-chain.png)
