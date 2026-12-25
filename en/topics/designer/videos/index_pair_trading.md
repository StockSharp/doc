# Indices and Pair Trading

Build a [index of two instruments](../strategies/using_visual_designer/elements/data_sources/index.md) based on closing prices. Calculate separately the difference between executable quotes of the same pair. In a copy of the history, shift one update of the second instrument by three seconds. In the example at 13:00:23 Moscow time, the pair becomes incomplete. The next signal is valid only after both times coincide within the specified window and the price condition is met.

> [!Video https://www.youtube.com/embed/Ykto-tjzTGk]
