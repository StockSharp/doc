# Strategie mit maximalem Volumen

[Ticks](../strategies/using_visual_designer/elements/data_sources/ticks.md) an Ihr eigenes Element übermitteln. Speichern Sie den Beginn des Minutenintervalls, das maximale Volumen und den Handelspreis. Die Bedingung `tick.Volume <= _maximum` ermöglicht es, Werte gleich oder kleiner als das Maximum zu überspringen. Um dies zu überprüfen, ersetzen Sie sie vorübergehend durch `tick.Volume < _maximum`. Ein zusätzlicher Breakpoint sollte im Debugger auftauchen, wenn Volumen gleich sind. Handelsaufträge sind nicht erforderlich, um Erfahrung zu sammeln.

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
