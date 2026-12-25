# Mapeamento de instrumentos

Consulte a secção [Correspondência instrumentos-ligações](../instruments_and_boards/matching_instruments_connections.md).

## Envie ao cliente um código de bolsa diferente

No painel **Instrumentos e conexões**, selecione **Hydra como servidor**. As duas primeiras colunas indicam o código e a praça de negociação do cliente. As duas à direita identificam o instrumento e a praça de negociação do adaptador. Preencha os dois pares de campos mesmo que os códigos coincidam.

![Correspondência de BTCUSDT@DEMO do cliente com BTCUSDT@BNB do adaptador](../../../images/hydra-server-symbol-map.png)

Preservar a correspondência. A partir do pedido do cliente, os dados de referência, em seguida, os dados de um dia conhecido pelo código `BTCUSDT@DEMO`. Comparar as velas com a série original `BTCUSDT@BNB`. Para controle, solicitar um instrumento não adicionado à tabela. A bolsa deve permanecer inalterada.
