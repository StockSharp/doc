# Composite elements

## Which inputs, outputs and properties does the strategy author see?

Open **Common → Add → Own elements → Diagram**. Create two branches for comparing current values with those from the previous candle. For each inner block, independently decide what to output externally.

1. In **Advanced settings → Common**, enable **Sockets** for the sources of the two lines and for the final **AND**. External output sockets of these elements appear. The dynamic input may have an additional spare socket.
2. In the comparison between **Now** and **Earlier**, enable **Parameters** so that operators can be changed in the strategy. Leave the flag for previous values of auxiliary elements disabled.
3. Save the element and add it to the strategy from the palette. Verify the names of external sockets and properties of each instance.

![Exposing ports and parameters of a composite block](../../../../images/designer-composite-ports.png)

When composing schemas, there are often sets of elements that form a complete functionality and can be used in different schemas or in one schema many times with different values of properties. Such sets of elements can be put into a separate composite element, which will be used further as any ordinary cube.

A composite element is a usual schema that is saved\/loaded\/edited as any strategy schema.

External socket composition is defined by the **Sockets** checkbox, and instance property availability is defined by the **Parameters** checkbox. Check these settings for each internal element.

We will consider the use of composite elements in the example of the moving average intersection strategy, which illustrates the use of the [Crossing](elements/common/crossing.md) composite element several times. The strategy can open a long position when the short moving average crosses the long one bottom-up, and a short position when the short moving average crosses the long one top-down. The schema of the part of the moving averages intersection strategy, where the moment of moving averages intersection is determined, is shown in the figure below:

![Designer Creating a composite elements 00](../../../../images/designer-creating-composite-elements-00.png)

Because moving average intersection differs only in its possible direction (short crosses from top to bottom or from bottom to top), the part of the schema that determines the moment of intersection can be taken out into a separate composite element. When you add this element to the schema, you specify the properties that define the moving average intersection algorithm. The schema of the composite element by which the intersection is determined is shown in the figure below:

![Designer Crossing 01](../../../../images/designer-crossing-01.png)

The diagram of the composite element consists of simple elements and is based on memorizing the current values (Prev In 1 and Prev In 2) and comparing the pairs, current (CurrComparison) and previous (PrevComparison) values with each other. Because each of the input values is used in two elements of the diagram, the elements of [Combination](elements/common/combination.md) (In 1, In 2) are placed at the input of the composite element, and they allow one input to be divided into two elements and pass the input value to the [Comparison](elements/common/comparison.md) and [Prev value](elements/common/prev_value.md) elements. When a new value arrives at the input, the current values are compared and a new value is passed to the [Prev value](elements/common/prev_value.md) element, from which the previous value for the current input is passed, then the previous values are compared. If both conditions are fulfilled, which is checked using the And [Logical condition](elements/common/logical_condition.md), then the value of the raised flag is passed to the output of the composite element, which can be used as a trigger for further action.

For the CurrComparison and PrevComparison cubes, the **Parameters** flag of the **Common** properties group is set. Therefore, the properties of these cubes were taken into the properties of the composite element [Crossing](elements/common/crossing.md), which will be further specified when using a composite element in the strategy schema.

![Designer Crossing 00](../../../../images/designer-crossing-00.png)

## Update a template and preserve settings in the diagram

Add two instances. For the first one, change **Now** from `>=` to `>`. Check the original element and the second instance. Then set **Now** to `>` and **Earlier** to `<=` in the template. Add a third instance from the palette to see its initial values.

Existing instances may store their settings. Verify operators for each, remove the trial block and [export the diagram with dependencies](../../export_import/export.md). Importing into a separate profile will show whether a single file is sufficient for transfer.

![Compare two values in consecutive bars](../../../../images/designer-composite-instance.png)

## Recommended content

[Display candles on chart](schema_samples/display_candles_on_chart.md)
