# Option desk

![Designer Options Board 00](../../../../../../images/designer-options-board-00.png)

The cube is used to display the option desk.

To display the **Option desk**, you need to add the **Option desk** graphic component.

### Incoming sockets

- **Model** – the calculation model (for example, Black-Scholes).

![Designer Options Board 01](../../../../../../images/designer-options-board-01.png)

![Designer Options Board 02](../../../../../../images/designer-options-board-02.png)

## Option chain for a single strike

Pass the selected [options](strikes.md) to the basket and connect the board. Before startup, add the corresponding graphical component. After receiving the list, the board itself requests data for its instruments.

For one strike, calculate the spread separately for the call and the put using ask price minus bid price. The sample snapshot gives 380 and 320 respectively. Restrict the input list to calls and check that the put side stays empty.

![Call and put quotes on the options chain](../../../../../../images/designer-option-desk.png)

## Recommended content

[Chart positions](chart_positions.md)
