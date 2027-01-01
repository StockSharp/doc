# User interface

The [Hydra](../hydra.md) window consists of a menu, a command bar below it, the **Tasks** and **Analytics** panels on the left, the **Logs** panel at the bottom and documents in the center: panels of sources, tools and market data. At the bottom of the window is the status bar.

![Hydra • Binance, ByBit A, ByBit B](../../images/hydra-user-interface-00.png)

## Menu

- **File** — adding [sources](data_sources.md) and tools, [general settings](misc/settings.md), [proxy settings](misc/network_settings.md), [settings reset](misc/settings_reset.md) and exit.
- **Market Data** — panels for viewing the market data of the storage: securities, boards, trades, order books, candles, order log, Level 1, news, transactions, positions, as well as the [chart](working_with_data/chart.md), analytics and the option desk.
- **Import** — [import](importing.md) of data from files, [synchronization](misc/synchronization.md) of the storage and building its index.
- **Server** — the [server mode](server_mode/settings.md): enabling it, network settings, users and subscriptions of clients.
- **Remotely** — remote control of Hydra via the Telegram bot ([Control Panel](../telegram_services/control_panel.md)) and the **Channels** window with the list of Telegram channels to which Hydra sends messages.

Use the globe in the title bar to change the language. The theme and support buttons are next to it. Open **File → About** to check the Hydra version.

On macOS, the menu moves to the system menu bar.

## Command bar

Use the toolbar below the menu to start and stop tasks, add a source, open the list of securities or view data in a table or on a [chart](working_with_data/chart.md).

## Tasks

On the **Tasks** panel on the left, the tasks are arranged in the **Sources** and **Tools** groups. A group shows the number of its tasks and the **+** button that adds a new one. A task shows a dot (green if the task is enabled), an icon, a name, a line with its current state and a switch; the clock icon shows that the task has working time set. A double-click opens the task panel, and a right-click opens a menu with the **Open** and **Delete** items.

![Tasks • Sources](../../images/hydra-user-interface-01.png)

While nothing is open in the center of the window, a welcome screen with the **Add sources** and **Add tools** buttons is shown there.

While a long operation is in progress — for example, a large storage is being read or a source is being added — the window is covered with a semi-transparent overlay describing what is being done.

## Task panel

Expand a security to see the date range, status and record count for each data type. Select a row to edit its dates below the table. For example, **Ticks** and **m5** candles can cover different periods. The pane on the right contains connection and task settings.

![Binance • Data types](../../images/hydra-user-interface-02.png)

## Status bar

The status bar shows the number of securities, connection status and counters for incoming data. The current operation and memory usage appear on the right.

## See also

[First start](first_start.md)

[Data sources](data_sources.md)
