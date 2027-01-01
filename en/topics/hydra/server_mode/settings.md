# Settings

[Hydra](../../hydra.md) can serve stored data to several applications. For example, [connect a remote storage](../../designer/market_data_storage/getting_started.md) in [Designer](../../designer.md) to test a strategy against Hydra’s history. For a custom client, see the [API](../../api.md) and [connecting via FIX](fix_fast_connectivity.md).

Open **Server → Network settings**. Choose the protocol and access method before you start the server for the first time.

![Server → Network settings](../../../images/hydra-server-menu.png)

In **General**, set **Protocol** and **Authorization**. The screenshot shows SBE with anonymous access. To manage your own accounts, choose **Custom**. The **Authorization** group contains the user storage settings.

![Basic server settings for protocol and authorization](../../../images/hydra-server.png)

Open **Advanced settings** and expand the group for your protocol, SBE or FIX, to set the address and session parameters. Check the data directory and storage format. Select a row to read its description below the grid.

## How request limits work

**Limits** sets the maximum number of records per request. With a limit of 1,000 candles, a request for 1,500 returns at most 1,000. Request the next part of the history separately. The **Ticks** limit also applies to Level 1. **Securities** caps the number of instruments returned by a single lookup.

![Per-request limits with the description of the selected Securities row](../../../images/hydra-server-limits.png)

## Users

Click **OK**, then enable **Server → Server mode**. Once the server is running with account-based authorization, you can open **Server → Users**.

![Users](../../../images/hydra-users.png)

The left side of the window has the list of users: **Add** creates a new one, **Delete** removes the selected one, **Save** writes the changes. On the right are the email and password of the selected user, the addresses from which the user is allowed to connect, and the user's rights: each is marked with a check box, and **Select all** and **Unselect all** mark or clear all of them at once.

While the server is running, **Server → Subscriptions** shows the data requested by each connected client.
