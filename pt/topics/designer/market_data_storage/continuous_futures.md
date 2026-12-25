# Futuros contínuos

Em **Dados de mercado**, crie um instrumento contínuo. Na aba **Expiração**, adicione contratos na ordem correta e defina o tempo de rollover para cada um. Verifique a zona horária da bolsa.

Para a fronteira de 25 de setembro de 2026, às 08:00:00 UTC, uma vela iniciando às 08:00 pertence ao contrato de setembro. As 08:05, já está em uso o contrato de dezembro. Se a fronteira for movida para 07:59:59, a vela às 08:00 passará para a parte de dezembro. Associe o preço à vela do contrato original. Uma lacuna na fronteira pode ser explicada pelo próprio encaixe dos contratos.

Veja também [Futuros Contínuos em Hydra](../../hydra/instruments_and_boards/continuous_futures.md).

![Dois contratos futuros na ordem de rolagem](../../../images/designer-rollover-chain.png)
