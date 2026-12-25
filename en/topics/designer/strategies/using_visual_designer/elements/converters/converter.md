# Converter

![Designer Converter 00](../../../../../../images/designer-converter-00.png)

The cube is used to convert complex objects into simple data types. For example, it allows you to get the value of the price step for the instrument.

### Incoming sockets

- **Any data** - a certain type of complex objects that are received.

### Outgoing sockets

- **Any data** - the value of the selected property for the received object.

### Parameters

- **Data type** - the type of data to be input. The type of the input parameter depends on the selected value.
- **Property** – the tree of selected type properties, which can be obtained at the output of the cube. The set of available properties depends on the selected data type and appears only after selecting the required data type.

## Round the price to the instrument’s tick size

The converter extracts the trade price and instrument step. If the step is 0.01, the price 305.235 lies between two acceptable levels. For practical purposes, round the purchase down to 305.23 and the sale up to 305.24. First, divide the value by the step, round it in the required direction, and multiply it back. The number of displayed digits only affects the appearance of the number.

![Rounding the sell price up to the next tick](../../../../../../images/designer-price-step.png)
