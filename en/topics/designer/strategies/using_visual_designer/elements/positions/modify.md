# Modify Position

![Designer position modify 00](../../../../../../images/designer-position-modify-00.png)

The "Modify Position" component is used to change a trading position based on specified conditions.

## Input Sockets

- **Security**: The instrument for which the position will be modified.
- **Trigger**: Signal to activate the modification of the position.
- **Portfolio**: The portfolio within which the operation occurs.
- **Volume** is required for operations without conditions, opening, increasing, and decreasing positions. For closing and reversal, the volume is determined based on the current position.
- **Last Price** and **Last Volume**: For "VWAP" and "Iceberg" algorithms, data about the last price and volume of the transaction are required.
- **Cancel**: Signal to cancel the position setup, for example, due to a timeout.

## Output Sockets

- **Order**: Information about the placed order.
- **Transaction**: Information about the transaction conducted on the order.
- **Balance**: This socket transmits information about the portion of the position that was not realized at the end of the position modification operation. The value returned by the socket indicates the result of the operation:
  - `0` means that the component successfully completed the position modification operation, and all planned actions were executed.
  - `-1` indicates that the component did not start the position modification due to a mismatch of the current position and the specified condition (for example, if the current position is different from zero and the condition was "OpenPosition").
  - Any value greater than `0` signals that the process of modifying the position was interrupted before its completion. This could happen due to cancellation through the scheme logic or an error during order registration.

## Parameters

- **Condition**: Position Modification Conditions:
  - **None** — an order of specified volume in the specified direction, including when the position is non-zero.
  - **Open position** — entry of the specified volume when the position is zero.
  - `ClosePosition`: Closes the current position.
  - `Decrease`: Reduces the size of the current position.
  - `Increase`: Increases the size of the current position.
  - `Reverse`: Places an order for double the absolute volume of the current position to obtain a position of the opposite sign after full execution.
- **Direction**: Specifies the direction for "OpenPosition" and "None", and serves as an optional filter for other conditions.
- **Algorithm**: Options include "Market Order", "VWAP", "Iceberg".
- **Part**: The fraction of the total volume that will be divided into smaller segments when using algorithms like "VWAP" or "Iceberg".

If the component receives a trigger while it has already started changing the volume, it ignores the new trigger. If the conditions for modification are incompatible with the current state of the position (for example, attempting to "OpenPosition" when a position is already open), the component immediately returns `-1` through the output socket **Balance**, indicating that the operation is not required and was not started.

## Note

For low-level order management, the [Order Registration](../orders/register.md) component can be used. For higher-level position management, this "Modify Position" component is recommended.

## Verify the resulting position

Choose buy, market execution and **Open position**. Connect the crossover signal to the trigger and a variable with value 1 to the volume input. If you leave the instrument and portfolio inputs unconnected, the block uses the strategy settings.

With an initial position of zero, find a buy in **Trades**. Check the **Balance** output. A zero value indicates that the entire required volume has been processed. After opening, a subsequent signal with the same condition returns −1. The command does not generate a second order.

![Buy signal connected to the position block](../../../../../../images/designer-position-fill.png)

## See Also

- [Order Registration](../orders/register.md)
