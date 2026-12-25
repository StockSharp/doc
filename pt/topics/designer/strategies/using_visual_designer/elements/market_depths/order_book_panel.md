# Painel de livro de ordens

![Designer Painel do livro de ordens](../../../../../../images/designer-order-book-panel.png)

O cubo foi concebido para apresentar o livro de ordens num componente gráfico especializado [Livro de ordens](../../../../user_interface/components/order_book.md).

O componente [Livro de ordens](../../../../user_interface/components/order_book.md) deve ser adicionado a partir do grupo [Componentes](../../../../user_interface/components.md) dos separadores **Backtest** ou **Negociação**. Pode encontrar mais detalhes sobre o componente [Livro de ordens](../../../../user_interface/components/order_book.md) na secção [Livro de ordens](../../../../user_interface/components/order_book.md).

### Conectores de entrada

- **Livro de ordens** - o livro de ordens que tem de ser apresentado.
- **Ordem** - uma ordem, cujo volume tem de ser apresentado na coluna *Volume próprio*.
- **Erro de ordem** - um erro no registo ou cancelamento de uma ordem, para o qual é necessário mostrar uma animação.

## Por que a tabela está vazia?

Verifique sequencialmente o [livro de ofertas](order_book.md), a conexão com o painel e a fonte selecionada do componente gráfico. Se múltiplas estratégias estiverem abertas, certifique-se de que a tabela pertença ao documento correto. Após completar o teste, mude para a aba adjacente e de volta. O último retrato obtido deve permanecer visível.

## Ver também

[Livro de ordens agrupado](grouped_order_book.md)
