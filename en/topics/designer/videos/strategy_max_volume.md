# Maximum volume strategy

Submit [ticks](../strategies/using_visual_designer/elements/data_sources/ticks.md) to your own element. Store the start of the minute, maximum volume, and trade price. The condition `tick.Volume <= _maximum` allows skipping values less than or equal to the maximum. To verify, temporarily replace it with `tick.Volume < _maximum`. A additional breakpoint should appear in the debugger when volumes are equal. Trade orders are not required for experience.

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
