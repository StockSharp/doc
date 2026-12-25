# IV book

![Designer Glass implied volatility 00](../../../../../../images/designer-order-book-implied-volatility-00.png)

The cube is used to calculate an order book of implied volatility.

### Incoming sockets

- **Model** – the calculation model (for example, Black-Scholes).
- **Order book** – the order book.

### Outgoing sockets

- **Order book** - the values of the order book of implied volatility.

## If part of the levels is missing

You need the order book of the option itself, the model, and the current price of the underlying asset. Verify that the latest trade on the underlying asset has arrived, that the price at the selected level is acceptable, and that the expiration date has not yet passed. The absence of a result for a specific price does not imply zero volatility.

Compare values before rounding. For example, 28.65486% and 28.65511% differ by less than 0.01 percentage point, although they may appear as 28.65 and 28.66 on the screen.

![Converting option quotes to implied volatility](../../../../../../images/designer-option-depth-input.png)

## Recommended content

[Option desk](option_desk.md)
