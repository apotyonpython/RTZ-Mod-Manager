# RTZ Mod Manager

Install, update, disable, and remove RTZ mods for GTA VI Story Mode on Windows.

[Download the latest Windows release](https://github.com/apotyonpython/RTZ-Mod-Manager/releases/latest) · [All releases](https://github.com/apotyonpython/RTZ-Mod-Manager/releases)

![Example mod library with separate icons for QuickCMD, RTZ Target, RTZ PolyZones, RTZ Inventory, and RTZ No NPC Mod](RTZ-Mod-Manager.png)

## Install or upgrade

You'll need 64-bit Windows, .NET Framework 4.8, and a compatible VISE installation. Use the manager for offline Story Mode.

1. Close the game, AmericasLauncher, and any running copy of RTZ Mod Manager.
2. Download the **Win64 ZIP** from the release assets. Extract it to a new folder outside your game folder and run `RTZ-Mod-Manager.exe`.
3. If you're upgrading, use the same Windows account to keep your library, settings, and backups. Check **Game directory**. To change it, open **Settings → Select folder** and choose `vise.ini` in your active VISE installation.
4. Select **Check for updates**. Choose **Install** next to a mod, review the destination, and confirm. If the manager recognizes an existing installation, choose **Import**.

## What's new in v0.1.0.4

RTZ Inventory has a green backpack and RTZ No NPC Mod has a coral crossed-out person. Mods without a preset icon show colored initials.

Upgrade the manager once to get automatic icon updates. The manager checks the GitHub catalog at startup, every hour while open, and when you select **Check for updates**. Icon changes appear even when **Auto-update mods** is off. You can keep your mods installed. If GitHub is unavailable, the manager uses the last saved catalog.

## Mod library

| Mod | What it does |
| --- | --- |
| [QuickCMD](https://github.com/apotyonpython/QuickCMD---Vise--Mod-Menu-PC--) | Run slash commands from an in-game console. Match the QuickCMD build to your VISE version. |
| [RTZ Target](https://github.com/apotyonpython/RTZ_Target) | Interact with vehicles through an action menu. Requires the VISE Luau plugin. |
| [RTZ PolyZones](https://github.com/apotyonpython/RTZ_PolyZones) | Draw, edit, and save interaction zones. v0.1.3 works with Target v0.1.5 and v0.1.6. Cursor drawing requires VISE 1.0.1. |
| [RTZ Inventory](https://github.com/apotyonpython/RTZ_Inventory/releases/tag/v0.4.3) | Manage your inventory. This pre-release is a work in progress and some features may not work. |
| [RTZ No NPC Mod](https://github.com/apotyonpython/RTZ_NoNPC) | Hide pedestrians, clear both pedestrians and traffic, or press F1 to restore normal streets. Requires VISE 1.0.1 with Luau. |

**Installing the Inventory pre-release**

Back up your save. Open **⋯ → GitHub releases** on the Inventory row and download `RTZ-Inventory-v0.4.3-Manager.zip`. Choose **⋯ → Install from file** and select that ZIP. While Inventory has only a pre-release, the manager may show **Check incomplete**. Open **Activity** for details. Other mods and icons can still refresh.

**Using Target with PolyZones**

For a supported manual installation, choose **Settings → Import existing zones**. You can update Target from v0.1.5 to v0.1.6 with PolyZones v0.1.3 enabled or disabled. The manager keeps that setting. Remove PolyZones first if you want to uninstall Target.

## Manage your mods

- With **Auto-update mods** on, the manager applies compatible, verified stable updates when the game and launcher are closed. You can turn off automatic updates for individual mods.
- To update manually, select **Check for updates**, then update one mod or choose **Update all**.
- Use a mod's switch to disable it temporarily. Disabled mods stay disabled through updates.
- To uninstall a mod, open **Manage** or **⋯** and choose **Remove**. The manager restores backed-up originals and keeps your configuration and saved zones.

Check **Coming soon** for announcements and **Activity** for recent changes or installation errors.
