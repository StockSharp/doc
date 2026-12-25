# Variable

![Designer Variable 00](../../../../../../images/designer-variable-00.png)

The cube is used to store values and pass the previously stored value further along the chain of elements.

### Incoming sockets

- **Any data** – the value of the selected type, which will be stored instead of the default value.
- **Trigger** – the signal (any value except `False`) that determines the point at which you need to pass the stored value through the output socket.

### Outgoing sockets

- **Any data** – the value of the selected type of passed data.

### Parameters

- **Data type** - the type of stored data within the variable, the type of the input and output parameters depends on the selected data type.
- **Value** - the default value that is stored in the variable. This value is used if no other values were received to the element input.
- **Raise on start** - when the checkbox is selected, the value will be passed when the strategy is started.

If the **Instrument** or **Portfolio** data type is selected, the default value may be missing. In this case, if the **Parameters** flag is set in the properties, when the strategy is executed, these data will be taken from the corresponding properties of the strategy.

## One volume for multiple orders

Connect a numeric variable to the volume inputs of both trading sides. Set the initial value to 1 and output the parameter to the strategy properties. In a separate backtest, change the volume of the instance to 3. Compare trades and final position. In the sample test, the position changed from +1 to +3, while the initial value on the diagram remained 1.

![Volume variable exposed in strategy settings](../../../../../../images/designer-volume-parameter.png)

## Recommended content

[Indexer](../converters/indexer.md)
