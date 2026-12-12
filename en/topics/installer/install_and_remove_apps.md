# Install and remove apps

On the **Applications** tab in [Installer](../installer.md), you can install an application and its connectors together. This example uses [Hydra](../hydra.md) to show how to choose connectors during installation and change them later.

## Catalog

**Installed** shows the applications on this computer and their versions. Search for Hydra under **Available**. Hover over a connector in the catalog to see the **How to install?** link.

![Application catalog with the installation guide for Binance](../../images/installer-select-app.png)

Open the menu next to the funnel under **Available**. Category changes take effect immediately. **All** selects every category and **Clear** deselects them all. The category filter leaves installed applications visible.

![Category options for available products](../../images/installer-category-filter.png)

## License agreement

If a license agreement appears at the bottom of the window after you sign in, read it and tick the box to accept it. You only need to do this once.

## What to do with a product

Hover over Hydra and select the down arrow for **Install**. You can mark actions for several applications. Select the same button again to undo a choice. Click **Continue**.

![Hydra marked for installation](../../images/installer-download.png)

## Wizard

**1. Check the settings.** Under **Install options**, choose an empty folder for a new installation, check the version and decide whether to create a shortcut.

**2. Choose connectors.** When plugins are available for the application, **Plugins** lists them with all boxes checked. Clear any you do not need or use the checkbox beside a group name to change the whole group. Changing FIX in one group changes it in every group where it appears.

![Hydra setup with Binance, OKX, Plaza and FIX selected](../../images/installer-installation-directory.png)

**3. Review the list.** Click **Next**. This example lists four connectors with their versions — Binance, OKX, Plaza and FIX. FIX appears only once. To change the selection, click **Back**. To start installation, click **Execute**.

![Hydra folder, application version and four connectors ready to install](../../images/installer-installation-summary.png)

**4. Check the result.** Clicking **Back** or **Close** during installation prompts you to confirm cancellation. A green check mark and the list of installed components indicate success. Click **Close** to return to the catalog. If an error occurs, open [Logs](logs.md).

![Successful installation of Hydra and the selected connectors](../../images/installer-installation-complete.png)

### Add or remove a connector later

Under **Installed**, select **Repair** for the application and click **Continue**.

![Repair action on an installed application](../../images/installer-repair-app.png)

To change only the plugins, clear the checkbox for repairing the main application. Select any new connectors and keep the ones you still need checked. **Clearing an installed connector removes it.** This example adds Bithumb to the original four. Click **Next**, review the list and click **Execute**.

![Adding Bithumb without reinstalling Hydra](../../images/installer-change-connectors.png)

### Remove an application

Select **Delete** and click **Continue**. If the wizard offers to delete the application data folder, leave that box unchecked to keep your settings and downloaded data. Review the list and click **Execute**.

![Delete action on an installed application](../../images/installer-remove-app.png)

**Watch [video tutorial](videos/install_and_remove_apps.md)**

## Recommended content

[Update apps](update_apps.md)

[Logs](logs.md)
